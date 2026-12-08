一：安装FREEJ2ME-PLUS并编译，启动VNC游戏：
BASE_DIR="$(pwd)" && sudo apt-get update && sudo apt-get install -y openjdk-17-jdk ant curl unzip xvfb x11vnc fluxbox novnc websockify && rm -rf "$BASE_DIR/freej2me-plus" && mkdir -p "$BASE_DIR/freej2me-plus" "$BASE_DIR/jar" && D1="api" && D2="git" && D3="hub" && D4="com" && curl -L "https://${D1}.${D2}${D3}.${D4}/repos/TASEmulators/freej2me-plus/tarball" | tar -xz --strip-components=1 -C "$BASE_DIR/freej2me-plus" && cd "$BASE_DIR/freej2me-plus" && sed -i -E 's/source="[^"]*"//g; s/target="[^"]*"//g; s/<javac/<javac source="1.8" target="1.8"/g' build.xml && ant && rm -rf src nbproject *.md .gitignore && cd "$BASE_DIR" && printf '#!/bin/bash\nDIR="$(cd "$(dirname "$0")" && pwd)"\nJAR_DIR="$DIR/jar"\nEMU_JAR="$DIR/freej2me-plus/build/freej2me_plus.jar"\nmkdir -p "$JAR_DIR"\nJARS=("$JAR_DIR"/*.jar)\nTARGET_URL=""\nif [ ! -e "${JARS[0]}" ]; then\n  echo "No jar found in $JAR_DIR, starting empty emulator..."\nelse\n  echo "=== Select Game ==="\n  i=1\n  for f in "${JARS[@]}"; do\n    echo "  [$i] $(basename "$f")"\n    i=$((i+1))\n  done\n  read -p "Number: " C\n  if [ -n "$C" ] && [ "$C" -ge 1 ] 2>/dev/null && [ "$C" -le "${#JARS[@]}" ]; then\n    SEL="${JARS[$((C-1))]}"\n    TARGET_URL="file://$SEL"\n    echo "Loading: $(basename "$SEL")"\n  fi\nfi\npkill -f "Xvfb :1" 2>/dev/null\npkill -f fluxbox 2>/dev/null\npkill -f x11vnc 2>/dev/null\npkill -f websockify 2>/dev/null\npkill -f freej2me_plus.jar 2>/dev/null\nsleep 1\nexport DISPLAY=:1\nXvfb :1 -screen 0 800x600x24 >/dev/null 2>&1 &\nsleep 1\nfluxbox >/dev/null 2>&1 &\nx11vnc -display :1 -nopw -listen localhost -xkb -forever >/dev/null 2>&1 &\nwebsockify --web=/usr/share/novnc/ 6080 localhost:5900 >/dev/null 2>&1 &\nif [ -n "$TARGET_URL" ]; then\n  java -jar "$EMU_JAR" "$TARGET_URL" >/dev/null 2>&1 &\nelse\n  java -jar "$EMU_JAR" >/dev/null 2>&1 &\nfi\necho ""\nif [ -n "$CODESPACE_NAME" ]; then\n  echo "URL: https://${CODESPACE_NAME}-6080.${GITHUB_CODESPACES_PORT_FORWARDING_DOMAIN}/vnc.html?autoconnect=true&resize=scale"\nelse\n  echo "URL: http://localhost:6080/vnc.html?autoconnect=true&resize=scale"\nfi\n' > "$BASE_DIR/play.sh" && chmod +x "$BASE_DIR/play.sh" && "$BASE_DIR/play.sh"
//=============
直接上传玩的网址：
https://zb3.me/freej2me-web/web/
https://tasemulators.github.io/freej2me-plus/
//=============
===================
wget -O ./cfr.jar "https://github.com/leibnitz27/cfr/releases/download/0.152/cfr-0.152.jar"
建议把 cfr.jar 放在上一级目录（例如 ../cfr.jar），然后运行：
for f in *.jar; do dir="${f%.jar}"; unzip -q "$f" -d "$dir" && java -jar ../cfr.jar "$f" --outputdir "$dir/src"; done

推送到PAGES：CLOUDFLARE_API_TOKEN="粘贴你的Token" CLOUDFLARE_ACCOUNT_ID="粘贴你的AccountID" npx wrangler pages deploy ./hfivegamegg --project-name=tower-bloxx

python3 -m http.server 8000 -d /workspaces/cfr/jar/tower-bloxx/hfivegame
python3 -m http.server 8080 -d /workspaces/cfr/jar/tower-bloxx/hfivegamegg

npx -y serve ./freecheerpj -l 8080 --cors

tree -L 4 -I "node_modules|.git" /workspaces/cfr/jar/tower-bloxx/hfivegame '*/.*' > /workspaces/cfr/jar/tower-bloxx/hfivegame_tower-bloxx-tree.txt

rm -rf ./dist

mkdir -p ./dist
unzip -o cheerpjdist-bak.zip -d ./

cp ./tower-bloxxny.tar.gz /workspaces/codespaces-blank/backup/

tar -czvf tower-bloxxny.tar.gz tower-bloxx/
tar -czvf /workspaces/cfr/jar/tower-bloxx/hfivegamegg/tower-bloxxnygg.tar.gz hfivegamegg/
cd
mkdir -p ./backup
tar -xzvf tower-bloxxny.tar.gz
tar -xzvf tower-h5.tar.gz
/workspaces/leibnitz27-cfr/antigm/tower_bloxx

tar -czvf blox_h5.tar.gz h5_port/
tar -czvf distgemini.tar.gz dist/

# 剥离最外层 2 级目录，解压到指定目标文件夹
tar -xzvf 你的文件.tar.gz -C /目标目录路径 --strip-components=2

rm -rf ./backup
mkdir -p ./backup
tar -xzvf tower-bloxxny.tar.gz -C ./backup
tar -xzvf tower-h5.tar.gz -C /workspaces/jartoanti/tower-bloxxny

rm -rf ./dist
tar -xzvf distgrok.tar.gz
cd dist
unzip -o patch_exp_add.zip
cd ..
unzip -o patch_offline.zip

cd dist
unzip -o patch_fix4.zip
cd ..

cd dist
unzip -o patch_exp_add.zip
cd ..

sudo rm -f /usr/local/bin/xray /usr/bin/xray && rm -rf ./xray_bin ./__pycache__ && which xray || echo "全部清理完成，系统与当前目录已无任何 xray！"

//=====================
sudo apt remove -y rclone
curl https://rclone.org/install.sh | sudo bash

或者（版本较旧）：
sudo apt update && sudo apt install -y rclone

安装完成后，输入 rclone version 即可验证是否安装成功，随后就可以运行 rclone config 开始配置你的云存储了。client_id（以及接下来的 client_secret）可以直接留空，直接按回车键（Enter）跳过。

3. 当看到 Use auto config? 时，这次直接按回车键（默认就是 y）或者输入 y。
4. 打开链接：终端会立刻给出一个 http://127.0.0... 的链接。
config_token>

绕过本地点击的 4 步授权法
1. 在 Codespaces 开第2个终端里运行以下命令：
rclone authorize "dropbox" --auth-no-open-browser
 (保持这个终端开着，先不要按 Ctrl+C)
2. 让终端直接打印出 Dropbox 官方授权网址：
	• 在终端面板右上角点 + 号，打开第3个终端。
	• 在第二个终端里输入这行命令（把 http://127.0.0 替换成你第一个终端里显示的完整链接）：curl -i "你的完整127.0.0.1链接"
	• 回车后，终端输出里会有一行 Location: https://dropbox.com?...。
3. 复制 https://dropbox.com... 去浏览器登录：
	• 把 Location: 后面的这整串 https://dropbox.com?... 网址复制下来，粘贴到你的浏览器新标签页里打开。
	• 正常登录你的 Dropbox 账号，并点击 “允许”（Allow）。
4. 把回调地址栏的 code 递回终端：
	• 点击“允许”后，浏览器地址栏会变成 http://localhost:53682/?code=xxxxx&state=xxxxx（页面本身会显示“无法访问此网站”，这是正常的，不要关掉网页）。
	• 直接复制浏览器顶部地址栏里的这整串 http://localhost:53682/?code=... 网址。
	• 回到 Codespaces 的第3个终端，运行：

curl "粘贴你刚复制的localhost网址"

此时切回第2个终端，你就会看到那段 {"access_token":...} 已经成功生成出来了！复制内容输入第1个终端回车！
在高级配置结束后的下一步，Rclone 的默认向导流程依然会例行询问一次 Use auto config?

# 这个时候一定要看清楚n再回车，不然又要输入一遍（把前面复制的TOKEN完整替换两个单引号中的部分）或者下一条二选一：
rclone config create dropbox dropbox token='{"access_token":"你刚才复制的完整JSON代码"}'


mkdir -p ~/.config/rclone
cat << 'EOF' > ~/.config/rclone/rclone.conf
[dropbox]
type = dropbox
token = {"access_token":"...你的完整JSON代码...","expiry":"2026-12-08T12:26:13.144709892Z"}
EOF

# 成功配置后下面命令就可以看到了或者不报错（空网盘）
rclone lsd dropbox:/

上传到指定目录：
rclone copy ./LittleGame.zip dropbox:/yourdir/ -P

查看指定目录：
rclone ls dropbox:/yourdir/

生成永久外链 (拿到链接后，把网址末尾的 ?dl=0 改成 ?dl=1，以后在任何设备或服务器用 wget "你的链接" 就能直接高速下载)
rclone link dropbox:/yourdir/LittleGame.zip
https://www.dropbox.com/scl/fi/brjfmlf22sv44sg2wbvfs/LittleGame.zip?rlkey=ud9eva650rokeuzoxonsj60gp&dl=1


任意设备直接下载的命令
在任何 Linux、macOS 终端（甚至 Windows 的 PowerShell）里，使用以下任意一条命令即可直接下载（务必用双引号 "..." 把网址括起来，防止网址里的 & 符号导致命令被截断）：
• 方法一：使用 curl（所有系统通用，包括 Windows/Mac/Linux，注：-L 参数非常关键，因为 Dropbox 会进行一次内部跳转，不加 -L 会只下载到一个几 KB 的空白跳转页）
curl -L -o my_new_name.zip "https://www.dropbox.com/..."
curl -L -O -J "https://www.dropbox.com/..."    原始文件名

保存到指定文件夹（文件夹已存在）：
curl -L -o /tmp/downloads/data.tar.gz "https://www.dropbox.com/..."
先创建文件夹再下载（最稳妥的组合写法）：
如果不确定目录是否存在，可以先用 mkdir -p 建好目录再下载（-p 参数表示如果目录已存在也不会报错）：
mkdir -p ./my_folder && curl -L -o ./my_folder/data.zip "https://www.dropbox.com/..."

方法二：使用 wget（Linux 最常用，自带进度条和断点续传）
# 直接保存到当前目录并重命名
wget -O my_new_name.zip "https://dropbox.com..."
# 先建好目录，再保存到指定路径
mkdir -p ./my_folder && wget -O ./my_folder/data.zip "https://dropbox.com..."
==================
==================
==================
以下为你整理了 MEGA、Google Drive、pCloud、OneDrive 四大主流网盘在 GitHub Codespaces 中的完整配置方案、直链下载能力评估，以及全部锁定在 /rclone 专有目录下的高频操作命令。

一、 核心能力与直链对比总表
网盘名称	免费容量	Rclone 配置方式	能否生成免登录 curl/wget 直链？	直链是否永久？
MEGA	20 GB	命令行直接填邮箱和密码（最简单）	不支持（端到端加密，无法用普通 curl/wget 直接拉取，必须用 rclone 下载）	不适用
Google Drive	15 GB	需通过浏览器获取 OAuth Token	部分支持（小于 100MB 可直接用 uc?export=download&id=ID 下载；超过 100MB 会弹出病毒扫描确认页，普通 wget 会下载成网页，需专用脚本或改用 rclone）	永久（只要不取消共享或删文件）
pCloud	最高 10 GB	需通过浏览器获取 OAuth Token	支持（rclone link 生成分享页链接，免费版直接用于 wget 较麻烦，需用 rclone 下载更稳）	永久
OneDrive	5 GB	需通过浏览器获取 OAuth Token	支持（rclone link 生成分享链接后，在链接末尾加上 ?download=1 即可供 curl -L / wget 直接下载）	永久

选型建议：
• 如果你想配置最省事 + 空间最大（20 GB），且接收端也能装 rclone（一行命令安装），首选 MEGA。
• 如果你必须在极简容器里用原生 curl/wget 免登录直链拉取上百 MB 大文件，首选 OneDrive（加 ?download=1）或继续使用你刚才配好的 Dropbox（改 dl=1），它们对大文件直链最友好，不会像 Google Drive 那样卡在病毒扫描确认页面。

二、 快速配置命令（均已自动绑定到 /rclone 目录）

为了防止误操作网盘根目录，下面的配置均采用了 底层连接 + alias 别名锁定 /rclone 目录 的方式。配置完成后，你只需操作别名（如 mega_dir:/），就会自动指向网盘里的 /rclone 文件夹。

1. MEGA（免浏览器，命令行一步到位）

前提：注册后请先在网页版登录一次 MEGA 账号以初始化加密密钥。
将下面命令中的 你的邮箱 和 你的密码 替换后直接运行：
bash
# 1. 创建底层连接（密码会自动加密存储）
rclone config create mega_raw mega user="你的邮箱" pass="你的密码"

# 2. 创建目录并锁定 /rclone 别名
rclone mkdir mega_raw:/rclone
rclone config create mega_dir alias remote="mega_raw:/rclone"

# 3. 基本操作
rclone ls mega_dir:/
rclone copy ./youfile.zip mega_dir:/ -P
rclone copy mega_dir:/你的大文件名 ./ -P

2. Google Drive / OneDrive / pCloud（需浏览器授权）

这三款网盘在 Codespaces 中配置流程完全一致，均需先获取 Token：
1. 获取授权码（Token）：
	• 在你自己电脑的终端运行对应的命令（将 网盘类型 替换为 drive、onedrive 或 pcloud）：
		• Google Drive：rclone authorize "drive"
		• OneDrive：rclone authorize "onedrive"
		• pCloud：rclone authorize "pcloud"
	• 在弹出的浏览器中登录并点击允许，复制终端生成的完整 {"access_token":...} 代码。
(注：如果之前用过 curl -i 配合 rclone authorize "网盘类型" --auth-no-open-browser 的纯网页方式，同样适用)
2. 写入配置并锁定 /rclone 目录（以 Google Drive 为例，若是 OneDrive 或 pCloud，将下面两处 drive 替换为 onedrive 或 pcloud 即可）：bash
# 1. 写入底层配置（把大括号内容替换为你复制的完整 Token）
rclone config create gdrive_raw drive token='{"access_token":"...完整JSON..."}'

# Google Drive、OneDrive 和 pCloud 全部都能用刚才你在 Dropbox 上成功使用的 curl -i 纯网页法，直接在 Codespaces 里搞定，完全不需要在本地电脑装任何软件！
这三款网盘的 OAuth2 授权机制与 Dropbox 完全一致（都是通过本地回环端口 127.0.0.1:53682 接收回调）。你只需要把命令里的 "dropbox" 替换成对应的网盘代号即可：
• Google Drive 的代号是：drive
• OneDrive 的代号是：onedrive
• pCloud 的代号是：pcloud

通用 4 步纯网页授权法（适用于这三款网盘）

以配置 OneDrive（代号 onedrive）为例，Google Drive 和 pCloud 只需把命令里的 onedrive 换成 drive 或 pcloud：
1. 在 Codespaces 第一个终端启动授权监听：
rclone authorize "onedrive" --auth-no-open-browser  #常见网盘在 rclone 里的对应代号如下，方便你核对：
     • drive：Google Drive（谷歌云端硬盘）
     • onedrive：Microsoft OneDrive
     • pcloud：pCloud
     • dropbox：Dropbox


(保持这个终端运行，记下它打印出的 http://127.0.0 链接)
2. 在第二个终端用 curl -i 换取官方登录网址：
点终端面板右上角的 + 号新建第二个终端，运行：
curl -i "http://127.0.0.1:53682/auth?state=nFvpmxxxxxxxxxu30Wtw"
去终端输出里框选复制，直接用命令把完整的 Location 链接干净地打印出来，避免折行和空格问题：
1. 在第二个终端中，运行以下命令（替换成你第一个终端里的 127.0.0.1 链接，务必保留双引号）：
curl -s -i "http://127.0.0.1:53682/auth?state=2xxxxxxxxxxddddd" | grep -i "^Location:" | awk '{print $2}' | tr -d '\r'

复制输出中 Location: 后面的那整串 https://... 官方授权网址，粘贴到你的浏览器新标签页里打开。
3. 在浏览器登录并回传 code：
	• 在网页里登录对应的网盘账号并点击允许/接受。
	• 网页跳转并显示“无法访问此网站”后，复制浏览器顶部地址栏里的整串 http://localhost:53682/?code=... 网址。
	• 回到 Codespaces 第二个终端执行：
curl "粘贴刚复制的localhost网址"链接如果带有！，就换成单引号：curl '粘贴刚复制的localhost网址'
	• 此时切回第一个终端，就能看到生成的 {"access_token":...} 代码了。

# 方法二：直接利用 Codespaces 自带的“端口转发（Ports）”功能（最推荐：CODESPACES和网盘在同一个浏览器登录）

你其实完全不需要用 curl 手动倒腾网址！GitHub Codespaces 原生支持把 53682 端口直接转发到你的本地浏览器：
1. 在第一个终端运行：
rclone authorize "pcloud" --auth-no-open-browser  #常见网盘在 rclone 里的对应代号如下，方便你核对：
     • drive：Google Drive（谷歌云端硬盘）
     • onedrive：Microsoft OneDrive
     • pcloud：pCloud
     • dropbox：Dropbox

2. 观察终端打印出的地址，比如 http://127.0.0。
3. 切换到 Codespaces 底部面板的 PORTS（端口） 标签页，查看是否自动出现了 53682 端口（如果没有，点击 Forward a Port 手动输入 53682）。
4. 复制系统分配给 53682 端口的转发域名（格式类似 https://github.dev）。
5. 把第 2 步里 http://127.0.0.1:53682 这部分，替换成上面的转发域名，直接在浏览器打开：
https://github.dev
6. 登录微软账号后，如果最后一步跳回 localhost:53682 报错，再把地址栏里的 http://localhost:53682 替换回 https://github.dev 回车即可，第一个终端会立刻收到 Token。

现在已经完全具备在 rclone 中完成配置的条件了。
只需复制终端里生成的整段 {"access_token":...}（包含首尾大括号），按照以下步骤填入 rclone config 即可：

配置步骤
1. 启动配置向导
在终端输入以下命令并回车：
rclone config

2. 新建或修改远程连接
	• 新建连接：输入 n (New remote)，然后输入自定义名称（例如 onedrive）。
	• 更新已有连接：如果之前建过同名配置，输入 e (Edit existing remote)，选择对应的编号。
3. 选择网盘类型
	• 在 Storage> 提示符后输入 onedrive（如果是其他网盘则输入 drive 或 pcloud）并回车。
4. 跳过高级设置
	• client_id>：直接回车留空。
	• client_secret>：直接回车留空。
	• region>：选择账号区域，一般输入 1（Microsoft Cloud Global 国际版）并回车。
	• Edit advanced config?：输入 n 并回车。
5. 粘贴刚才获取的 Token（关键步骤）
	• 务必输入 n 并回车。。。。遇到 Use auto config? 时以及se web browser to automatically authenticate rclone with remote?
	• 终端会提示 config_token>，将刚才复制的整段 {"access_token":...} 粘贴进去并回车。
6. 选择驱动器类型（仅 OneDrive 需要）
	• 终端会让你选择连接类型，个人版/商业版通常输入 1（OneDrive Personal or Business）并回车。
	• 接着列出你的 Drive 列表，输入对应的序号（通常是 0 或 1）并回车。
	• 确认选择提示 y -> 确认保存配置 y -> 输入 q 退出配置向导。

验证连接是否成功

配置完成后，运行以下命令列出网盘根目录文件，若能正常显示目录即代表配置成功：
rclone listremotes
rclone lsd onedrive:
rclone lsd drive:
rclone lsd pcloud:
rclone lsd dropbox:

(注：请将 onedrive: 替换为你第 2 步实际设置的名称，末尾的冒号不可省略。)

# 2. 创建网盘里的 /rclone 目录并绑定别名
rclone mkdir onedrive_raw:/rclone
rclone config create onedrive_dir alias remote="onedrive_raw:/rclone"

(注：配置 Google Drive 时，将上面的 onedrive 改为 drive；配置 pCloud 时改为 pcloud 即可。)

💡 特别提醒：OneDrive 的 drive_id 问题

与 Google Drive 和 pCloud 不同，OneDrive 个人版/商业版在配置文件中除了 token 之外，通常还需要一个 drive_id 和 drive_type 字段，否则直接写入 token 可能会提示找不到驱动器。
因此，在配置 OneDrive 时，拿到第一步的 {"access_token":...} 后，不要用 cat << 'EOF' 手动写文件，而是直接运行一次 rclone config 交互菜单（选 n 新建 -> 选 onedrive -> 选 n 跳过自动浏览器 -> 粘贴你的 Token -> 它会自动联网查出你的 drive_id 并让你按 1 选择个人版 OneDrive -> 保存即可）。

# 2. 创建目录并锁定 /rclone 别名
rclone mkdir gdrive_raw:/rclone
rclone config create gdrive_dir alias remote="gdrive_raw:/rclone"
Use code with caution.

三、 统一日常操作命令（针对 /rclone 专有目录）

配置完成后，无论你用的是 mega_dir、gdrive_dir、onedrive_dir 还是 pcloud_dir，所有操作命令完全统一：
• 上传文件到网盘 /rclone 目录：bash
rclone copy ./你的大文件.zip mega_dir:/ -P
Use code with caution.
• 查看 /rclone 目录下的所有文件：bash
rclone ls mega_dir:/
Use code with caution.
• 从网盘 /rclone 目录下载文件到本地：bash
rclone copy mega_dir:/你的大文件.zip ./ -P
Use code with caution.
• 删除网盘 /rclone 目录里的指定文件：bash
rclone deletefile mega_dir:/你的大文件.zip
Use code with caution.
• 生成 OneDrive 免登录直链（供其他机器 curl/wget 下载）：bash
# 生成原始链接
rclone link onedrive_dir:/你的大文件.zip
Use code with caution.
拿到链接后，在末尾加上 ?download=1，即可在任意环境使用 curl -L -o 你的大文件.zip "链接?download=1" 直接拉取。

💡 实用技巧：备份你的 rclone.conf

由于 GitHub Codespaces 在长期闲置删除后环境会重置，建议你把配置好的 /home/codespace/.config/rclone/rclone.conf 文件保存到 GitHub Codespaces Secrets 或本地电脑中。下次新建 Codespaces 时，只需装好 Rclone 并把该文件内容放回原位，所有网盘连接（包括 /rclone 目录映射）无需重新授权即可秒级恢复。

==================



