### zhifubao/Zhifubao_Pay_C `POST`
这个接口的返回值需要app解耦

参数|定义
---|---
order_id|订单号
price|支付金额 *100（比如1分钱传1）

响应（直接返回结果）：
partner="2088511217961490"&out_trade_no="ishareishare1441796506"&subject="响马帮服务"&body="www.xiangmabang.com"&total_fee="0.01"&notify_url="http%3A%2F%2F123.57.229.77%2Findex.php%2Fzhifubao%2FZhifubao_Callback_C"&service="mobile.securitypay.pay"&_input_charset="UTF-8"&return_url="http%3A%2F%2Fm.alipay.com"&payment_type="1"&seller_id="xmb@xiangmabang.com"&it_b_pay="1m"&sign="fQdUPplmwyterzJTz7Fbd7HifrX%2BrI6Zi0sGWyN4gmG%2FzmaVyDSI0pMO8V5AmYp46H8f05n%2FRvGQNwQ%2BkaTHKYHWPyAmzanJhkWunTDOTsDSrnf7yXIg2YuVxyUoZYw1rJnernCqMuBxKSbigPv6WVdTxtVtOeXjBbsnlW6VHho%3D"&sign_type="RSA"
```