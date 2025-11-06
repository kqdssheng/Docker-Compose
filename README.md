> 诗书非药能医俗，道德无根可树人。

## 前言

自用容器模板，方便即取即用。

## 容器介绍

| 文件                                                         | 功能                           | 备注                                                         |
| ------------------------------------------------------------ | ------------------------------ | ------------------------------------------------------------ |
| [awesome-compose](https://github.com/docker/awesome-compose) | 提供各种**编程环境**的部署样本 | 面向开发                                                     |
| [Compose-Examples](https://github.com/Haxxnet/Compose-Examples) | 提供各种**应用环境**的部署样本 | 面向应用                                                     |
| ===                                                          | ===                            | ===                                                          |
| [edge.yaml](https://docs.linuxserver.io/images/docker-msedge/#docker-compose-recommended-click-here-for-more-info) | 可网页访问的 Edge 浏览器       | 3000 对应 http，3001 对应 https。                            |
| [frps.yaml](https://hub.docker.com/r/fatedier/frps)/[frpc.yaml](https://hub.docker.com/r/fatedier/frpc) | 内网穿透-服务端/客户端         | 启动容器前需自行创建 `/etc/frp/frps.toml` 文件。 [frps.toml](https://github.com/fatedier/frp/blob/dev/conf/frps.toml)/[frpc.toml](https://github.com/fatedier/frp/blob/dev/conf/frpc.toml) 指令参考。 |
| [openlist.yaml](https://github.com/OpenListTeam/OpenList)    | 网盘文件融合共享               | 5244 对应 http，首次使用 admin 密码在后台                    |
| [portainer.yaml](https://docs.portainer.io/start/install-ce/server/docker/linux#docker-compose) | Docker 可视化管理              | 9443 对应 https                                              |
| [speedtest.yaml](https://github.com/openspeedtest/Speed-Test) | 带宽网速测试                   | 3000 对应 http，3001 对应 https。                            |
| [tailscale.yaml](https://tailscale.com/kb/1282/docker?q=docker#code-examples) | 异地组网客户端                 | 建议使用微软账户注册，认证时国内外网络均可通。               |
|                                                              |                                |                                                              |

## 杂七杂八

1. 容器启动命令：`docker compose -f xx.yaml up -d`
2. 将 `docker run` 命令转换为 `docker compose` 文件的在线工具：https://www.composerize.com/
3. 部分国内镜像加速站难以拉取的镜像，可前往 https://docker.aityp.com/ 寻找；或使用代理的方式去拉取，代理的设置方法可参考[此文章](https://kqdssheng.vercel.app/docs/Windows/%E5%A1%AB%E5%9D%91%E8%AE%B0%E5%BD%95#7docker-%E4%BB%A3%E7%90%86%E8%AE%BE%E7%BD%AE%E7%9A%84%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A1%B9)。