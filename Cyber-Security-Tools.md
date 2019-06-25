* [科来网络分析系统](http://www.colasoft.com.cn/download/capsa.php)
> 科来网络分析系统是一款专业的通过抓取网络数据包进行网络检测，网络协议分析工具，可实时监测网络传输数据，全面透视整个网络的动态信息。除了能实时检测每台电脑的上网情况，邮件收发情况，网络登录情况，网络流量外，还具有强大的数据包解码分析功能，可诊断网络故障，定位网络瓶颈，检测网络安全隐患。
* Nessus   
>【问题】   
> 修改"Nessus Web Server IP"到固定的地址，当地址动态分配发生变更后导致无法访问Web Portal管理Nessus   
【修复方案】   
> 通过停服务替换默认的 "Nessus Preferences Database：config_file"恢复初始配置可以修复   
> Location of the configuration file that contains the engine preference settings:   
> Windows: C:\ProgramData\Tenable\Nessus\conf\nessusd.db   
【参考链接】   
> [The Advanced Settings page allows you to manually configure Nessus.](https://docs.tenable.com/nessus/Content/SettingsAdvanced.htm)
