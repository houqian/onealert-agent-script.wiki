Welcome to the onealert-agent-script wiki!
# Nagios篇
## 现在提供了三个环境的使用脚本.
1. 运行脚本:
* **nagios-pre-install-v2.0-localhost.sh[本机本人用]**
* **nagios-pre-install-v2.0-test.sh[内部测试用]** 
* **nagios-pre-install-v2.0-product.sh[线上使用]**

2. 前置环境
 对应使用环境的alert一定要首先跑通.

3. 运行命令:
格式:
`NAGIOS_APPKEY=your-nagios-appkey sh -c "$(curl -L https://raw.githubusercontent.com/houqian/onealert-agent-script/master/your-runtime-script)"`
### for example
`NAGIOS_APPKEY=d7f29018-7095-02a5-79b6-86b1efea7607 sh -c "$(curl -L https://raw.githubusercontent.com/houqian/onealert-agent-script/master/nagios-pre-install-v2.0-localhost.sh)"`