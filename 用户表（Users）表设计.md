users 用户表
=====================
|field                            |data-type                               |comment
----------------------------------|----------------------------------------|-------
|id                               | NumberLong                             |用户标识id 读取旧表user_id 字段数据
|email                            | String                                 |用户邮箱地址
|email_verified                   | Boolean                                |用户邮箱是否通过验证
|password                         | String                                 |用户登录密码
|gender                           | String                                 |用户性别[‘male’,’female’]
|birthday                         | Date                                   |用户出生日期
|constellation                    | String                                 |用户星座
|school                           | String                                 |用户学校 
|city                             | String                                 |用户所在城市
|biography                        | String                                 |用户简介
|signature                        | String                                 |用户签名
|avatar_url                       | String                                 |用户头像URL
|qq                               | String                                 |用户QQ
|phone                            | String                                 |用户手机号码
|phone_verified                   | Boolean                                |用户手机号码是否验证
|full_name                        | String                                 |用户全名
|education                        | String                                 |用户学历
|address                          | Array                                  |用户地址