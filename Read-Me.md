# 接口类型

* push_message_to_single 对单个用户推送
* push_message_to_list 通过 client_id 群推
* push_messag_to_app 通过 app_id 群推，给所有符合条件的客户端推送

# 支持推送类型

* 透传 payload
* 点击推送启动应用
* 点击通知打开网页
* 点击通知下载应用(iOS 不支持)

# 通知模板类型

## 透传模板 TransmissionTemplate

* app_id
* app_key
* transmission_type
* transmission_content
* push_info 设定 iOS APN 通知参数

## 通知模板 NotificationTemplate

* app_id
* app_key
* transmission_type
* transmission_content
* push_info 设定iOS APN通知参数
* title 通知标题
* text 通知内容
* logo 通知图标名称，含后缀，需要在客户端开发时嵌入
* logo_url 通知图片网址，含后缀，可以使用网络图片当做通知的图标
* is_ring 是否振动。true 振动, false 不振动。默认振动
* is_vibrate 是否可清除。true 可清除,false 不可清除。默认可清除。
* is_clearable 是否立即启动应用。1 为立即启动

## 通知链接模 LinkTemplate

* 暂时未完成

## 通知栏弹框下载模版 NotyPopLoadTemplate

* 暂时未完成

# Message 基本参数解释

* transmission_type 1 代表程序立刻启动，其他值代表等待客户端自启动
* transmission_content 需要透传的内容
* is_offline 当用户不在线时，是否离线存储，默认值：是
* offline_expire_timea 离线有效时间，单位毫秒，默认值：12 小时

# AppMessage 附加参数解释

除支持 Message 基本参数外，AppMessage 还支持如下参数

* app_id_list app_id 数组
* phone_type_list 通知接收者的手机操作系统类型数组，此参数为可选参数建议不设置
* province_list 省名称数组，此参数为可选参数
* tag_list 标签数组，此参数为可选参数

