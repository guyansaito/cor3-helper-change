make little change on account of Femtoce11/cor3-helper.
远征结束后会因为无法自动将物品收回仓库导致连续远征终端。
修复内容：

collect.all 只有明确收到以下错误时才会判断为满仓：

Insufficient stash capacity
stash.error.insufficient_capacity
其他错误改为独立的 COR3_WS_COLLECT_ERROR，不会再把空仓库误报为满仓。

open.container 的失败响应不再被当作成功，而是发送 COR3_WS_CONTAINER_OPEN_ERROR。

自动领取响应增加 expedition ID 校验，忽略旧远征、手动操作和迟到响应，避免错误关闭当前自动派遣。

open.container 和 collect.all 的请求关联改为 FIFO 队列，减少并发操作导致响应错绑的问题。

延迟执行的打开容器和领取奖励任务会验证当前 expedition ID，避免旧定时器操作新的远征。

清空仓库后，恢复逻辑会：

重新启用 auto-send；
清除旧的满仓状态；
主动请求最新远征数据；
继续已有完成远征的领取流程，或进入下一次远征。
空仓库现在会显示实际容量，例如 0 / 100，不再显示成无意义的 -- / --。

未知的远征启动错误不会再被伪装成启动成功，也不会永久阻塞后续自动远征。


虽然报错仍然在，东西也收不到仓库里，但是仍会进行下一次远征。
远征物品会在邮箱里手动接收。
p.s. 我认为是仓库逻辑改了导致的问题，如果邮箱没有上限的话也不是不能解决问题。
