>接口地址：http://platapi.vipicare.com/
======用户相关接口======


=====用户认证=====

> 请求地址 : /user-guest/auth
> 请求方法 : POST
> 请求参数

|参数字段|参数类型|必选|备注|请求方式|
|username|string|是|用户名|POST|
|openid|string|是|微信id|POST|
|auth_type|int|是|证件类型(1:身份证 2:健康卡号)|POST|
|auth_number|string|是|身份证号或健康卡号|POST|

> 异常返回数据

<code>
{
    "code": 20000,
    "message": "该用户已绑定微信,不可重复绑定!",
    "content": []
}
</code>

> 正常返回数据

<code>
{
    "code": 0,
    "message": "认证成功",
    "content": {
        "key": "17112231655702632",
        "mobile": "182****5821",
        "openid": "132132"
    }
}
</code>