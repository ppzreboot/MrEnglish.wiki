# TODO
+ 用户拒绝 github 授权登录
+ logout in setting page

##### 下个版本
+ 菜单
+ 历史管理
+ 收藏管理

##### 下下个版本
+ 生成短文
+ 管理短文（删改查）

##### 其他
+ AI 释义（重点：词根词缀、联想记忆、inflection、derivation、componding、例句等）
+ Login with email
+ 生成短文时，允许用户自定义（至少一部分）题词
+ 诵读
+ 杂项放在 setting 页面里（比如 github 仓库地址）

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
