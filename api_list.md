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
| [api/ba](api_baCreate) | 建立贴吧|POST|
| [api/user/ba](api_baFollow) | 关注贴吧|POST|
| [api/user/ba](api_baIndex) |获取用户关注贴吧列表|GET|
##删除资源接口,均使用标准成功失败返回
| Router | description |method|
| ------ | ----------- |-----|
| /api/post | 删除帖子接口|Delete|
| /api/floor| 删除楼接口|Delete|
| /api/comment| 删除评论接口|Delete|
| /api/ba| 删除贴吧关注接口|Delete|
