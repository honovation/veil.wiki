1. 使用enqueue_after避免处理job时数据库没有提交
1. enqueue job应该在数据库事务中以保证数据库和queue的一致性，enqueue失败则数据库会回滚事务，数据库提交事务失败则依赖job处理程序识别对应的凭据不存在
1. 尽量提供诸如数据记录id等reference，处理job时再根据这个reference从数据库读取更多信息
1. 处理Job时，要判断Job是否valid  
    * 前提是否成立：比如数据记录id可能因为数据库事物提交失败对应的记录不存在  
    * 识重：避免重复处理（因为一个Job可能enqueue多次，也就是at-least-one）
1. 必要时考虑网络状态不稳定等原因，按一定策略重新尝试处理Job