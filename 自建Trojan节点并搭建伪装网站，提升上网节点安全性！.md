[域名购买、托管](https://github.com/xiaochaib/chaiwiki/wiki/%E8%87%AA%E5%BB%BATrojan%E8%8A%82%E7%82%B9%E5%B9%B6%E6%90%AD%E5%BB%BA%E4%BC%AA%E8%A3%85%E7%BD%91%E7%AB%99%EF%BC%8C%E6%8F%90%E5%8D%87%E4%B8%8A%E7%BD%91%E8%8A%82%E7%82%B9%E5%AE%89%E5%85%A8%E6%80%A7%EF%BC%81#%E5%9F%9F%E5%90%8D%E8%B4%AD%E4%B9%B0%E6%89%98%E7%AE%A1)
可使用Goday：[官网](https://www.godaddy.com/)或namesilo等域名注册商购买域名，推荐使用namesilo，免费的whois隐私保护！
NameSilo官网：[namesilo官网](https://www.namesilo.com/?rid=1cfe997de/)
PING工具：[ping工具（检测解析域名是否生效）](https://ping.chinaz.com/)

[# SSH连接工具](https://github.com/xiaochaib/chaiwiki/wiki/%E8%87%AA%E5%BB%BATrojan%E8%8A%82%E7%82%B9%E5%B9%B6%E6%90%AD%E5%BB%BA%E4%BC%AA%E8%A3%85%E7%BD%91%E7%AB%99%EF%BC%8C%E6%8F%90%E5%8D%87%E4%B8%8A%E7%BD%91%E8%8A%82%E7%82%B9%E5%AE%89%E5%85%A8%E6%80%A7%EF%BC%81#-ssh%E8%BF%9E%E6%8E%A5%E5%B7%A5%E5%85%B7)
任选其中一个即可
FinalShell(推荐):[FinalShell下载](http://www.hostbuf.com/t/988.html)
MobaXterm:[MobaXterm官网](https://mobaxterm.mobatek.net/)

[安装Trojan（自带伪装网站）](https://github.com/xiaochaib/chaiwiki/wiki/%E8%87%AA%E5%BB%BATrojan%E8%8A%82%E7%82%B9%E5%B9%B6%E6%90%AD%E5%BB%BA%E4%BC%AA%E8%A3%85%E7%BD%91%E7%AB%99%EF%BC%8C%E6%8F%90%E5%8D%87%E4%B8%8A%E7%BD%91%E8%8A%82%E7%82%B9%E5%AE%89%E5%85%A8%E6%80%A7%EF%BC%81#%E5%AE%89%E8%A3%85trojan%E8%87%AA%E5%B8%A6%E4%BC%AA%E8%A3%85%E7%BD%91%E7%AB%99)
[1、必要更新操作(Debian/Ubuntu)](https://github.com/xiaochaib/chaiwiki/wiki/%E8%87%AA%E5%BB%BATrojan%E8%8A%82%E7%82%B9%E5%B9%B6%E6%90%AD%E5%BB%BA%E4%BC%AA%E8%A3%85%E7%BD%91%E7%AB%99%EF%BC%8C%E6%8F%90%E5%8D%87%E4%B8%8A%E7%BD%91%E8%8A%82%E7%82%B9%E5%AE%89%E5%85%A8%E6%80%A7%EF%BC%81#1%E5%BF%85%E8%A6%81%E6%9B%B4%E6%96%B0%E6%93%8D%E4%BD%9Cdebianubuntu)
apt update -y && apt install -y curl socat wget
**注意：**如果是centos系统，则分别运行yum update -y和yum install -y curl socat wget

[如果是Vultr，需要开放端口](https://github.com/xiaochaib/chaiwiki/wiki/%E8%87%AA%E5%BB%BATrojan%E8%8A%82%E7%82%B9%E5%B9%B6%E6%90%AD%E5%BB%BA%E4%BC%AA%E8%A3%85%E7%BD%91%E7%AB%99%EF%BC%8C%E6%8F%90%E5%8D%87%E4%B8%8A%E7%BD%91%E8%8A%82%E7%82%B9%E5%AE%89%E5%85%A8%E6%80%A7%EF%BC%81#%E5%A6%82%E6%9E%9C%E6%98%AFvultr%E9%9C%80%E8%A6%81%E5%BC%80%E6%94%BE%E7%AB%AF%E5%8F%A3)
Vultr目前机器只默认开放SSH端口22，其它一些端口全部需要手动开放，复制以下命令运行就行

apt-get install firewalld -y && firewall-cmd --zone=public --add-port=443/tcp --permanent && firewall-cmd --zone=public --add-port=80/tcp --permanent && firewall-cmd --zone=public --add-port=22/tcp --permanent && firewall-cmd --reload
[2、申请证书](https://github.com/xiaochaib/chaiwiki/wiki/%E8%87%AA%E5%BB%BATrojan%E8%8A%82%E7%82%B9%E5%B9%B6%E6%90%AD%E5%BB%BA%E4%BC%AA%E8%A3%85%E7%BD%91%E7%AB%99%EF%BC%8C%E6%8F%90%E5%8D%87%E4%B8%8A%E7%BD%91%E8%8A%82%E7%82%B9%E5%AE%89%E5%85%A8%E6%80%A7%EF%BC%81#2%E7%94%B3%E8%AF%B7%E8%AF%81%E4%B9%A6)
[ping工具（检测解析域名是否生效）](https://ping.chinaz.com/)
首先需要申请证书 安装Acme

curl https://get.acme.sh | sh
“你的邮箱”改成你的邮箱地址

~/.acme.sh/acme.sh --register-account -m 你的邮箱
“你的域名”改成你前面解析好的域名

~/.acme.sh/acme.sh --issue -d 你的域名 --standalone
正式安装Trojan

`curl -O https://raw.githubusercontent.com/xiaochaib/trojan_atrandys/edit/trojan_mult.sh && chmod +x trojan_mult.sh && ./trojan_mult.sh`
[获取Trojan配置信息](https://github.com/xiaochaib/chaiwiki/wiki/%E8%87%AA%E5%BB%BATrojan%E8%8A%82%E7%82%B9%E5%B9%B6%E6%90%AD%E5%BB%BA%E4%BC%AA%E8%A3%85%E7%BD%91%E7%AB%99%EF%BC%8C%E6%8F%90%E5%8D%87%E4%B8%8A%E7%BD%91%E8%8A%82%E7%82%B9%E5%AE%89%E5%85%A8%E6%80%A7%EF%BC%81#%E8%8E%B7%E5%8F%96trojan%E9%85%8D%E7%BD%AE%E4%BF%A1%E6%81%AF)
复制以下路径到FinalSheel中访问，找到server.conf直接在FinalShell中打开

/usr/src/trojan
如需要更改密码，修改server.conf后重新上传，再运行以下命令重启trojan生效

systemctl restart trojan
[BBR加速](https://github.com/xiaochaib/chaiwiki/wiki/%E8%87%AA%E5%BB%BATrojan%E8%8A%82%E7%82%B9%E5%B9%B6%E6%90%AD%E5%BB%BA%E4%BC%AA%E8%A3%85%E7%BD%91%E7%AB%99%EF%BC%8C%E6%8F%90%E5%8D%87%E4%B8%8A%E7%BD%91%E8%8A%82%E7%82%B9%E5%AE%89%E5%85%A8%E6%80%A7%EF%BC%81#bbr%E5%8A%A0%E9%80%9F)
四合一 BBR Plus / 原版BBR / 魔改BBR一键脚本（Centos 7, Debian 8/9, Ubuntu 16/18 测试通过）

wget -N --no-check-certificate "https://raw.githubusercontent.com/chiakge/Linux-NetSpeed/master/tcp.sh" && chmod +x tcp.sh && ./tcp.sh
[客户端下载](https://github.com/xiaochaib/chaiwiki/wiki/%E8%87%AA%E5%BB%BATrojan%E8%8A%82%E7%82%B9%E5%B9%B6%E6%90%AD%E5%BB%BA%E4%BC%AA%E8%A3%85%E7%BD%91%E7%AB%99%EF%BC%8C%E6%8F%90%E5%8D%87%E4%B8%8A%E7%BD%91%E8%8A%82%E7%82%B9%E5%AE%89%E5%85%A8%E6%80%A7%EF%BC%81#%E5%AE%A2%E6%88%B7%E7%AB%AF%E4%B8%8B%E8%BD%BD)
Trojan-windows客户端：[v2rayN下载](https://github.com/2dust/v2rayN/releases)

安卓：[V2RayNG](https://github.com/2dust/v2rayNG)
苹果MAC OS：[V2RayU下载](https://github.com/yanue/V2rayU/releases)
IOS：App Store中，登录非国区账号，安装Shadowrocket小火箭（推荐，协议支持全面、便宜）
不管是iPad平板还是iPhone手机，比较推荐的科学上网软件必定是：Shadowrocket，但是需要注册一个非国区或美区账号才能进行购买，目前是2.99美刀约20块人民币，注册美区账号和充值购买也非常简单，请参考以下两篇文章。
如何注册美区Apple ID:https://zhuanlan.zhihu.com/p/635054054
美区账号如何充值：https://zhuanlan.zhihu.com/p/636121931