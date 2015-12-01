# SeTieba API 列表

| Router | description |method|
| ------ | ----------- |-----|
| [/api/auth](api_auth) | 用户登录接口 |POST|
| [/api/register](api_register) | 用户注册接口 |POST|
| [/api/hotPosts](api_hotPosts) | 获取热门帖子接口|GET|
| [/api/post/create](api_postCreate) | 发帖接口|POST|
| [/api/post/{pid} ](api_postDetail) | 获取帖子详情接口|GET|
| [/api/floorDetail](api_floorDetail) | 获取帖子楼和评论|GET|
| [/api/replyPost](api_replyPost) | 回复帖子接口|POST|
| [/api/comFloor](api_comFloor) | 评论楼接口|POST|

##删除资源接口
| Router | description |method|
| ------ | ----------- |-----|
| [/api/post](api_comDe) | 删除帖子接口|Delete|
| [/api/floor](api_floorDe) | 删除楼接口|Delete|
| [/api/comment](api_comDe) | 删除评论接口|Delete|