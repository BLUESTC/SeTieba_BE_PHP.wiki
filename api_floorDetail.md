#  获取帖子楼和评论

`/api/floorDetail GET`

### 参数

| name | type | require | descrition |
| --- | ---- | ----- | ---- |
| pid| String | true | |
| limit | String | true ||
| skip| String | true | |
### 返回结果  

```js

{

    "errno": 0,

    "msg": "success",

    "floorSum": 2,

    "floors": [

        {

            "fid": 1,

            "uid": 1,

            "content": "this is floor one",

            "pics": null,

            "at_users": null,

            "created_at": 1448711254,

            "updated_at": 1448711254,

            "commentsSum": 2,

            "comments": [

                {

                    "cid": 1,

                    "from_id": 1,

                    "to_id": 2,

                    "content": "this is a comment",

                    "pics": null,

                    "at_users": null,

                    "created_at": 1448711254,

                    "updated_at": 1448711254

                },

                {

                    "cid": 1,

                    "from_id": 1,

                    "to_id": 2,

                    "content": "this is a comment",

                    "pics": null,

                    "at_users": null,

                    "created_at": 1448711254,

                    "updated_at": 1448711254

                }

            ]

        },

        {

            "fid": 2,

            "uid": 1,

            "content": "this is floor one",

            "pics": null,

            "at_users": null,

            "created_at": 1448711254,

            "updated_at": 1448711254,

            "commentsSum": 0,

            "comments": []

        }

    ]

}
```