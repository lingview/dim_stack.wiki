
## 大模型相关功能
> 次元栈目前已支持大模型文章内容审核以及文章内容生成
>

### 大模型配置&使用

![](./images/large_model_configuration_interface.png)

#### 文章审核模块的默认提示词（请谨慎修改提示词）
大模型审核开启后，所有新发布的文章都会优先进行大模型分析，如果审核通过将直接发布，审核违规将直接违规不会通知管理员审核（如果文章作者认为模型判断有误可以自行联系管理员），如果是系统调用出现问题会自动降级到通知有审核权限人员对文章进行审核

![](./images/article_review_default_prompt.png)

#### 文章生成默认提示词（请谨慎修改提示词）
文章生成模块开启后用户可以在文章编辑器快捷调用大模型生成文章

![](./images/article_generation_default_prompt.png)

![](./images/article_generation_demo_1.png)

![](./images/article_generation_demo_2.png)

![](./images/article_generation_demo_3.png)

