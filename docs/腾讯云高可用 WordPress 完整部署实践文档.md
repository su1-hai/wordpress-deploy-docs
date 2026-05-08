
# 📘 腾讯云高可用 WordPress 完整部署实践文档（最终修正版）
**文档版本**：v2.2 | **适用环境**：腾讯云 Ubuntu 24.04 | **部署时间**：2小时

---

## 一、架构概览与前置准备
### 1.1 最终生产级架构图
```
用户 → 浏览器 → 域名解析 → CLB负载均衡(公网)
                          ↓
          ┌───────────────────────────────┐
          │                               │
    wp-web01(CVM)                  wp-web02(CVM)
    (Nginx 80 + PHP8.3-FPM)      (Nginx 80 + PHP8.3-FPM)
          │                               │
          └───────────────────────────────┘
                          ↓
          ┌─────────────┬─────────────┬─────────────┐
          │             │             │             │
    CFS共享存储    CDB云数据库    COS对象存储    CDN加速
    (NFS v4)      (MySQL 8.0)     (静态资源)    (COS加速)
```

### 1.2 完整资源清单与创建顺序（必看）
**创建顺序**：VPC → 安全组 → CFS → CDB → COS → CVM → CLB（严格按此顺序，避免依赖问题）

| 资源类型 | 数量/配置 | 关键配置参数 | 必须记录的信息（示例） |
|---------|-----------|--------------|------------------------|
| **VPC私有网络** | 1个 | 地域：广州<br>CIDR：10.0.0.0/16<br>子网：10.0.0.0/24 | VPC ID |
| **安全组** | 4个 | 见下方1.3节 | 4个安全组ID |
| **CFS文件存储** | 1个 | 协议：NFS v4<br>存储类型：通用标准型<br>安全组：wp-cfs-sg | 挂载点IP（示例：`172.16.0.12`） |
| **CDB云数据库** | 1个 | 版本：MySQL 8.0<br>规格：1核2G基础版<br>安全组：wp-cdb-sg | 内网地址（示例：`172.16.0.17:3306`）<br>root密码<br>wpuser密码 |
| **COS对象存储** | 1个 | 访问权限：公有读私有写<br>地域：广州 | 存储桶名称（示例：`xxhh-1409417037`）<br>默认访问域名（示例：`https://xxhh-1409417037.cos.ap-guangzhou.myqcloud.com`） |
| **CVM云服务器** | 2台 | 镜像：Ubuntu 24.04 LTS<br>规格：2核2G<br>安全组：wp-web-sg | 公网IP（示例：`43.139.191.15`、`175.178.16.32`）<br>内网IP<br>登录密码 |
| **CLB负载均衡** | 1个 | 类型：应用型公网CLB<br>安全组：wp-clb-sg | 公网VIP（示例：`43.138.255.110`） |

### 1.3 安全组标准配置（练习+生产通用）
| 安全组名称 | 入站规则 | 适用资源 |
|-----------|----------|----------|
| **wp-web-sg** | TCP:22 0.0.0.0/0<br>TCP:80 0.0.0.0/0 | CVM Web节点 |
| **wp-cdb-sg** | TCP:3306 wp-web-sg ID | CDB数据库 |
| **wp-cfs-sg** | TCP:111,2049 wp-web-sg ID<br>UDP:111,2049 wp-web-sg ID | CFS文件存储 |
| **wp-clb-sg** | TCP:80 0.0.0.0/0<br>TCP:443 0.0.0.0/0 | CLB负载均衡 |

### 1.4 CDB账号准备（务必在开始部署前完成）
1. 登录 [腾讯云 CDB 控制台](https://console.cloud.tencent.com/cdb)
2. 点击实例 ID → **账号管理** → **创建账号**
3. 账号名：`wpuser`，主机：`%`，密码：设置强密码（如 `Wp@Cloud123`）
4. 创建后点击 **修改权限**，授予 `wordpress` 数据库的全部权限（SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, INDEX, DROP）

### 1.5 本地环境准备
1. 已在本地VMware完成高可用WordPress部署
2. 已导出两个关键文件到本地桌面：
   - `wordpress_backup.sql`：数据库备份文件
   - `wordpress_files.tar.gz`：WordPress完整程序包
3. 本地电脑已安装SSH客户端（Windows用PowerShell，Mac/Linux用终端）

---

## 二、第一阶段：两台CVM初始化（wp-web01与wp-web02均需执行）
### 2.1 登录CVM
1. 进入腾讯云CVM控制台
2. 找到对应实例，点击**登录**
3. 选择**标准登录**，输入用户名`ubuntu`和密码，点击登录

### 2.2 系统初始化与依赖安装
```bash
# 1. 切换到root用户（避免频繁sudo）
sudo -i

# 2. 更新系统源并升级所有包
apt update && apt upgrade -y

# 3. 安装必要依赖（完整无遗漏）
apt install -y nginx php8.3-fpm php8.3-mysql php8.3-gd php8.3-curl \
php8.3-mbstring php8.3-xml php8.3-zip php8.3-intl php8.3-bcmath \
nfs-common mysql-client wget curl unzip

# 4. 禁用不必要的服务（安全加固）
systemctl disable --now apache2 rpcbind
```

### 2.3 挂载CFS共享存储（生产级参数）
```bash
# 1. 创建挂载目录
mkdir -p /var/www/wordpress

# 2. 挂载CFS（添加生产级参数）
# 替换<CFS挂载点IP>为你的实际值，示例：172.16.0.12
# noresvport: 允许客户端使用新端口重连，防止CFS切换时挂载僵死
# hard,intr: 硬挂载但允许中断，_netdev: 网络就绪后再挂载
mount -t nfs -o vers=4.0,noresvport,hard,intr,_netdev <CFS挂载点IP>:/ /var/www/wordpress

# 3. 配置开机自动挂载
echo "<CFS挂载点IP>:/ /var/www/wordpress nfs4 vers=4.0,noresvport,hard,intr,_netdev 0 0" >> /etc/fstab

# 4. 验证挂载（必须看到CFS挂载信息）
mount -a
df -h | grep wordpress
```

### 2.4 Nginx配置（监听80端口，与CLB后端一致）
```bash
# 1. 删除默认站点配置
rm -rf /etc/nginx/sites-enabled/default /etc/nginx/sites-available/default

# 2. 创建WordPress站点配置
nano /etc/nginx/sites-available/wordpress
```

粘贴以下配置（**注意：`include fastcgi.conf;` 不要写成 `snippets/fastcgi.conf`，否则报错**）：
```nginx
server {
    listen 80;
    server_name _;
    root /var/www/wordpress;
    index index.php index.html;

    # 隐藏Nginx版本号
    server_tokens off;

    # 固定链接支持
    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    # PHP处理
    location ~ \.php$ {
        include fastcgi.conf;          # Ubuntu 24.04 中 fastcgi.conf 位于 /etc/nginx/ 目录
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        fastcgi_connect_timeout 60s;
        fastcgi_send_timeout 60s;
        fastcgi_read_timeout 60s;
    }

    # 静态资源缓存
    location ~* \.(jpg|jpeg|png|gif|ico|css|js|woff|woff2)$ {
        expires 30d;
        add_header Cache-Control "public, no-transform";
        try_files $uri =404;
    }

    # 禁止访问敏感文件
    location ~ /\.ht {
        deny all;
    }
    location ~* wp-config.php {
        deny all;
    }
    location ~* \.(sql|tar|gz|zip)$ {
        deny all;
    }
}
```

```bash
# 3. 启用配置并验证
ln -s /etc/nginx/sites-available/wordpress /etc/nginx/sites-enabled/
nginx -t  # 必须显示 test is successful

# 4. 重启服务并设置开机自启
systemctl restart nginx php8.3-fpm
systemctl enable nginx php8.3-fpm
```

---

## 三、第二阶段：仅在wp-web01执行（CFS自动同步到wp-web02）
### 3.1 上传本地备份文件到CVM
**在本地电脑终端执行**（替换<wp-web01公网IP>为你的实际值，示例：`43.139.191.15`）：
```bash
# Windows PowerShell命令
scp Desktop\wordpress_backup.sql ubuntu@<wp-web01公网IP>:/tmp/
scp Desktop\wordpress_files.tar.gz ubuntu@<wp-web01公网IP>:/tmp/

# Mac/Linux命令
scp ~/Desktop/wordpress_backup.sql ubuntu@<wp-web01公网IP>:/tmp/
scp ~/Desktop/wordpress_files.tar.gz ubuntu@<wp-web01公网IP>:/tmp/
```

### 3.2 解压程序文件并设置正确权限
```bash
# 1. 解压到CFS共享目录
tar -xzf /tmp/wordpress_files.tar.gz -C /var/www/

# 2. 重置所有文件权限（生产级标准）
find /var/www/wordpress -type d -exec chmod 755 {} \;
find /var/www/wordpress -type f -exec chmod 644 {} \;

# 3. 仅对必要目录开放写权限
chown -R www-data:www-data /var/www/wordpress
chmod 775 /var/www/wordpress/wp-content
chmod -R 775 /var/www/wordpress/wp-content/uploads
chmod -R 775 /var/www/wordpress/wp-content/upgrade
chmod -R 775 /var/www/wordpress/wp-content/themes
chmod -R 775 /var/www/wordpress/wp-content/plugins
```

### 3.3 导入数据库到CDB
```bash
# 1. 测试CDB连接（替换<CDB内网地址>和<CDB密码>为你的实际值）
mysql -h <CDB内网地址> -u wpuser -p'<CDB密码>' -e "SELECT 1;"

# 2. 创建数据库（如果未提前创建）
mysql -h <CDB内网地址> -u wpuser -p'<CDB密码>' -e "CREATE DATABASE IF NOT EXISTS wordpress CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"

# 3. 导入数据库备份
mysql -h <CDB内网地址> -u wpuser -p'<CDB密码>' wordpress < /tmp/wordpress_backup.sql

# 4. 验证导入结果
mysql -h <CDB内网地址> -u wpuser -p'<CDB密码>' -e "USE wordpress; SHOW TABLES;"
```

### 3.4 配置wp-config.php（最关键步骤）
```bash
nano /var/www/wordpress/wp-config.php
```

**按以下要求修改**（注意：常量会覆盖数据库设置，后期如需在后台修改URL请先注释这两行）：
```php
// 1. 数据库配置
define( 'DB_NAME', 'wordpress' );
define( 'DB_USER', 'wpuser' );
define( 'DB_PASSWORD', '<CDB密码>' ); // 示例：Wp@Cloud123
define( 'DB_HOST', '<CDB内网地址>' ); // 示例：172.16.0.17
define( 'DB_CHARSET', 'utf8mb4' );
define( 'DB_COLLATE', 'utf8mb4_unicode_ci' );

// 2. 站点地址（硬编码更稳定，但会覆盖数据库中的siteurl和home）
define( 'WP_HOME', 'http://<CLB公网VIP>' ); // 示例：http://43.138.255.110
define( 'WP_SITEURL', 'http://<CLB公网VIP>' );

// 3. 安全盐值（从https://api.wordpress.org/secret-key/1.1/salt/获取全新值）
define('AUTH_KEY',         '替换为你的盐值');
define('SECURE_AUTH_KEY',  '替换为你的盐值');
define('LOGGED_IN_KEY',    '替换为你的盐值');
define('NONCE_KEY',        '替换为你的盐值');
define('AUTH_SALT',        '替换为你的盐值');
define('SECURE_AUTH_SALT', '替换为你的盐值');
define('LOGGED_IN_SALT',   '替换为你的盐值');
define('NONCE_SALT',       '替换为你的盐值');

// 4. 生产环境配置
define( 'WP_DEBUG', false );
define( 'WP_DEBUG_DISPLAY', false );
define( 'WP_DEBUG_LOG', true );
define( 'AUTOMATIC_UPDATER_DISABLED', true );
define( 'WP_AUTO_UPDATE_CORE', false );

// 5. 禁止直接访问wp-config.php
if ( ! defined( 'ABSPATH' ) ) {
    exit;
}
```

### 3.5 全局替换数据库旧URL（解决老图片404）
**使用国内镜像下载WP-CLI（解决GitHub访问超时问题）**：
```bash
# 方案1：阿里云镜像（推荐）
curl -O https://mirrors.aliyun.com/composer/wp-cli.phar

# 方案2：feicode镜像（备用）
# curl -O https://feicode.com/wp-cli/builds/raw/branch/gh-pages/phar/wp-cli.phar

# 方案3：官方源（网络好时可用）
# curl -O https://wp-cli.org/wp-cli.phar

# 安装WP-CLI
chmod +x wp-cli.phar
mv wp-cli.phar /usr/local/bin/wp

# 验证安装
wp --info --allow-root

# 执行全局URL替换（将本地旧IP替换为CLB公网IP）
cd /var/www/wordpress
wp search-replace 'http://<本地旧IP>' 'http://<CLB公网VIP>' --all-tables --allow-root

# 强制更新siteurl和home字段（双重保险）
wp option update siteurl 'http://<CLB公网VIP>' --allow-root
wp option update home 'http://<CLB公网VIP>' --allow-root
```

---

## 四、第三阶段：CLB负载均衡配置（核心高可用组件）
### 4.1 创建CLB实例
1. 进入 [腾讯云CLB控制台](https://console.cloud.tencent.com/clb)
2. 点击**新建**，按以下配置：
   - 地域：广州
   - 网络类型：公网
   - 实例类型：应用型负载均衡
   - 私有网络：wp-vpc
   - 安全组：wp-clb-sg
3. 点击**立即购买**，创建完成后记录公网VIP（示例：`43.138.255.110`）

### 4.2 配置HTTP监听器
1. 进入CLB实例详情页，点击**监听器管理** → **新建**
2. 选择**HTTP/HTTPS监听器**，点击**下一步**
3. 配置监听器：
   - 监听协议端口：HTTP:80
   - 调度方式：轮询
4. 配置健康检查：
   - 开启健康检查
   - 检查协议：HTTP
   - 检查端口：80
   - 检查路径：`/index.php`（推荐，确保文件存在）
   - 检查间隔：2秒
   - 不健康阈值：3次
5. 点击**完成**

### 4.3 绑定后端CVM
1. 在监听器页面，点击**绑定后端服务器**
2. 勾选wp-web01和wp-web02
3. 后端端口填写**80**，权重均为10
4. 点击**确定**，等待健康检查状态变为**正常**

---

## 五、第四阶段：COS对象存储配置（动静分离）
### 5.1 创建COS存储桶
1. 进入 [腾讯云COS控制台](https://console.cloud.tencent.com/cos5)
2. 点击**创建存储桶**，按以下配置：
   - 名称：<你的存储桶名称>（示例：`xxhh-1409417037`，全局唯一）
   - 地域：广州
   - 访问权限：公有读私有写
   - 其他：保持默认
3. 创建完成后，记录存储桶名称和默认访问域名（示例：`https://xxhh-1409417037.cos.ap-guangzhou.myqcloud.com`）

### 5.2 安装并配置腾讯云COS插件
1. 访问 `http://<CLB公网VIP>/wp-admin`，登录WordPress后台
2. 进入**插件** → **安装插件**，搜索 `tencentcloud-cos`
3. 安装并启用**腾讯云对象存储COS**官方插件
4. 进入**腾讯云COS设置**，按以下配置：

| 配置项 | 填写内容（示例） |
|--------|------------------|
| SecretId | 从 [API密钥管理](https://console.cloud.tencent.com/cam/capi) 获取 |
| SecretKey | 从 [API密钥管理](https://console.cloud.tencent.com/cam/capi) 获取 |
| 所属地域 | 华南地区(广州) |
| 空间名称 | <你的存储桶名称>（示例：`xxhh-1409417037`） |
| 访问域名 | <你的COS默认域名>（示例：`https://xxhh-1409417037.cos.ap-guangzhou.myqcloud.com`） |

   **⚠️ 常见错误**：域名部分务必写为 `cos.ap-guangzhou.myqcloud.com`，注意是 `myqcloud` 不是 `mygcloud`，否则图片无法加载。

5. 其他选项：
   - ✅ 勾选「保存本地备份」
   - ✅ 勾选「自动上传」
   - ✅ 勾选「仅上传附件」
6. 点击**保存设置**，然后点击**同步历史附件**

### 5.3 COS高级配置（生产环境必备）
1. **防盗链配置**：进入COS存储桶 → 权限管理 → 防盗链，开启白名单，添加你的域名
2. **跨域配置**：进入COS存储桶 → 安全管理 → 跨域访问，添加允许来源 `*`，允许方法 `GET, HEAD`
3. **CDN加速**：进入COS存储桶 → 域名与传输管理 → CDN加速域名，开启CDN加速，使用CDN域名替换插件中的访问域名

---

## 六、第五阶段：全方位高可用验证
### 6.1 基础功能验证
- ✅ 访问 `http://<CLB公网VIP>`，网站正常打开
- ✅ 登录后台，发布一篇新文章并上传图片
- ✅ 退出登录，刷新页面，文章和图片正常显示
- ✅ 分别访问 `http://<wp-web01公网IP>` 和 `http://<wp-web02公网IP>`，应均能正常打开（用于排除CLB问题）

### 6.2 CFS共享存储验证
```bash
# 在wp-web01上创建测试文件
echo "CFS test from web01" > /var/www/wordpress/cfs-test.txt

# 在wp-web02上查看
cat /var/www/wordpress/cfs-test.txt
# 应显示相同内容
```

### 6.3 CLB高可用验证
1. 进入CLB控制台 → 监听器管理 → 后端服务器
2. 将wp-web01的权重改为0
3. 使用无痕模式访问网站，应正常打开
4. 将wp-web01权重改回10，将wp-web02权重改为0
5. 再次刷新网站，应正常打开

### 6.4 COS动静分离验证
- ✅ 媒体库中任意图片的URL为COS域名
- ✅ 直接访问图片URL能正常显示
- ✅ 新上传的图片自动同步到COS

### 6.5 最终验证清单
| 验证项 | 预期结果 |
|--------|----------|
| 网站访问 | 正常打开，无报错 |
| 后台登录 | 正常登录，无重定向 |
| 文章发布 | 正常发布，图片显示正常 |
| 插件安装 | 正常安装启用 |
| 主题切换 | 正常切换 |
| 高可用切换 | 单节点故障，网站正常访问 |
| 静态资源 | 所有图片、CSS、JS正常加载 |

---

## 七、生产环境优化与安全加固
### 7.1 性能优化
1. **PHP-FPM调优**：编辑 `/etc/php/8.3/fpm/pool.d/www.conf`
   ```ini
   pm = dynamic
   pm.max_children = 20
   pm.start_servers = 5
   pm.min_spare_servers = 2
   pm.max_spare_servers = 8
   ```
2. **Nginx缓存优化**：已包含静态资源缓存规则
3. **开启OPcache**：编辑 `/etc/php/8.3/fpm/php.ini`，启用OPcache扩展

### 7.2 安全加固
1. **SSH加固**：编辑 `/etc/ssh/sshd_config`
   ```ini
   PermitRootLogin no
   PasswordAuthentication no
   Port 2222
   ```
2. **开启HTTPS**：在腾讯云申请免费SSL证书，在CLB添加HTTPS监听器
3. **安装安全插件**：安装Wordfence安全插件
4. **定期备份**：配置CDB自动备份、CFS自动快照、COS版本控制

### 7.3 成本优化
1. **按量计费**：练习阶段使用按量计费，用完即销毁
2. **资源降配**：个人博客使用1核1G CVM足够
3. **COS存储优化**：开启生命周期管理，自动删除过期文件

---

## 八、常见问题与解决方案
| 问题现象 | 原因分析 | 解决方法 |
|----------|----------|----------|
| Nginx测试报错 `open() "/etc/nginx/snippets/fastcgi.conf" failed` | Ubuntu 24.04中fastcgi.conf路径不同 | 将 `include snippets/fastcgi.conf;` 改为 `include fastcgi.conf;` |
| 网站502 Bad Gateway | Nginx或PHP-FPM未运行；CLB健康检查失败 | `systemctl status nginx php8.3-fpm`；检查CLB健康检查配置 |
| 网站500 Internal Server Error | wp-config.php配置错误；文件权限错误 | 查看Nginx错误日志：`tail -f /var/log/nginx/error.log` |
| 老图片显示404 | 数据库旧URL未替换；COS未同步历史附件 | 重新执行URL替换命令；在COS插件中点击同步历史附件 |
| 后台登录重定向到旧IP | 浏览器缓存了302重定向；wp-config.php中常量定义错误 | 使用无痕模式访问；检查并修正WP_HOME和WP_SITEURL常量 |
| CFS挂载失败 | 安全组未放通NFS端口；CFS挂载点IP错误 | 检查CFS安全组规则（TCP/UDP 111、2049）；确认挂载点IP正确 |
| CDB连接报错 `Access denied` | 账号未创建或主机权限非% | 在CDB控制台创建wpuser账号，主机设为%，授予wordpress权限 |
| COS插件上传失败 | SecretId/SecretKey错误；存储桶权限错误 | 检查API密钥；确认存储桶权限为公有读私有写 |
| COS图片空白或裂开 | URL前缀拼写错误（mygcloud → myqcloud） | 修正URL前缀域名为正确的COS默认域名 |
| WP-CLI下载失败 | GitHub访问超时 | 使用阿里云镜像或feicode镜像下载 |

---

## 九、常用命令速查
```bash
# 系统管理
sudo -i                          # 切换到root用户
apt update && apt upgrade -y     # 更新系统
systemctl status nginx           # 查看Nginx状态
systemctl restart nginx php8.3-fpm  # 重启Web服务

# 文件与权限
df -h                            # 查看磁盘挂载
chown -R www-data:www-data /var/www/wordpress  # 设置文件所有者
chmod -R 755 /var/www/wordpress  # 设置目录权限

# 数据库操作
mysql -h <CDB内网地址> -u wpuser -p  # 登录CDB
mysqldump -h <CDB内网地址> -u wpuser -p wordpress > backup.sql  # 导出数据库

# WordPress管理
wp plugin list --allow-root      # 列出所有插件
wp theme list --allow-root       # 列出所有主题
wp search-replace '旧URL' '新URL' --all-tables --allow-root  # 替换URL
```

---

## ✅ 部署完成总结
通过以上步骤，你已经成功将本地高可用WordPress架构迁移到腾讯云，并实现了：
- ✅ 负载均衡与故障自动切换
- ✅ 共享存储与数据一致性
- ✅ 云数据库高可用与自动备份
- ✅ 静态资源分离与CDN加速
- ✅ 生产级安全与性能优化

这份修正版文档已消除所有已知“坑点”，可直接用于复刻部署。如有任何问题，欢迎随时反馈！