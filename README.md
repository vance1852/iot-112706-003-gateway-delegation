# 泵房网关委托接管联调

供站务联调两代采集终端、两类网关委托与在途只读取样。凭据标号均为合成记录。 站点、班次和观测均为合成资料，设备端只在本机回环地址监听。

## 本地运行

使用 Python 3.11 和标准库。运行资料检查、启动设备接口并核对接口行为的命令如下。

```text
python device_peer.py inspect
python device_peer.py serve
python -m unittest -v
```

换一套演练时，给 inspect 或 serve 指定 --case，目录里放 station.json 和 wire.ndjson。端口默认 8076，可通过 --port 指定。

## 站点资料

网关编号可以出现在不同站点。grants 的 relay 与 request 独立授权。新版以设备确认的 grant 序列建立接管，旧版以符合清单的本机会话建立。回放以凭据登记号模拟可信签发结果。valid_s 左闭右开。 未有连通证据的终端路径视为待查。

at 和时窗均为演练秒。bounds 是设备本地时间换算所得的可能现场区间，左右界都可能取到。

## 设备接口

- GET /station 返回当前站点资料。
- POST /advance 接收含 through 的 JSON 对象，公布截至该游标的观测。开始时未公布任何观测。
- GET /events 使用 after 和 limit 按到达顺序读取已经公布的观测，返回 events 与 next。after 为已读的最后游标，默认 0。limit 默认为 100，最大 500。at 表示到达时刻，fields 内单独给设备观察时刻，可以比先前收到的观测早。
- POST /commands 接收包含 target、operation、ref 的 JSON，可带 params。202 表示设备侧收件，返回收件序号和 ref。
- GET /commands 返回本次模拟会话收到的请求，可在设备台交叉核对。事先采集的观测须由 /advance 公布。

inspect_session 面向终端；sample_once 面向实际网关，params 带 terminal 与接续业务引用。

## 观测字段

- `grant`  id、station、terminals、gateway、relay、request、valid_s、stamp。登记号 stamp 模拟受信签发记录。
- `revoke`  id、effective_s、reason。
- `attached`  terminal、gateway、grant、boot、local_session、at_s。旧机型的 grant 可为 null，另有 observed_grants 表示终端确认的会话清单。
- `reading`  terminal、gateway、grant、boot、seq、bounds、mm。
- `request`  ref、terminal、expires_s。
- `claim`  ref、gateway、terminal、boot、local_ref、phase；phase 是 picked 或 unused。unused 是设备与网关共同确认可接续的状态。
- `result`  terminal、gateway、boot、local_ref、original_ref、bounds、mm，旧机型可能没有 original_ref。
- `connectivity`  gateway、terminal、up、at_s，是网关到终端的现场可达状态。
