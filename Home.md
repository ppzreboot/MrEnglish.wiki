# TODO
+ environment variable
+ free dictionary api (发音、例句等）
+ 融合多种接口的 lookup
+ 分开 lookup 与 add word，把 add word 功能放前端
+ 用户拒绝 github 授权登录
+ logout in setting page

# Features

+ 单词
    + 查单词 (llm, dictionary api)
    + \* 导入单词
    + 导出单词
    + 保存 llm 查询的单词
    + ~~tag~~
        + ~~sys tag & user tag~~
+ 短文学习
    + 翻译
    + 选中单词，并添加到单词本
+ 短文
    + 生成短文，包含特定的单词 (llm)
    + 短文编辑
    + 生成短文朗读 (提供多种人声)
    + \* 人声管理
+ 用户额度
    + 24 小时内，2 篇短文
    + 查单词不能依赖 llm
+ \* system
    + user perference (local cache)
        + 上次使用的人声
        + 优先的 lookup api

# Solutions
##### 单词释义来源
+ ecdict (英汉)
+ (根据 ecdict 的 lemma 查）merriam-webster (英英, audio) (cache to mongo: 英英、音标、audio)

##### 音频文件存储（单词读音，句子读音）
+ 直接存在磁盘里，走 cdn -> 被缓存

##### 语音合成
[浏览器内置](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API)
