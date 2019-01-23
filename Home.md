
### 1、用户登录
* URL：http://localhost:8080/Login
* method:POST
* request  
```
    {  
       "username":"wangxiaoming",  
       "password":"111111"  
    }
```
* response  
_success_  
```
    {  
       "code":2000,  
       "msg":"OK",  
       "data":{  
           "username":"wangxiaoming"  
       }  
    }
```  
_fail-1_  
```
   {
       "code": 1,
       "msg": "账号不存在",
       "data": {}
   }  
```  
_fail-2_  
```
   {
       "code": 1,
       "msg": "密码错误",
       "data": {}
   }  
```  
### 2、更改密码
* URL: http://localhost:8080/ChangePW
* method: POST
* request
```
   {
      "username":"wangxiaoming",
      "newpassword":"10001"
   }
```
* response  
_success_  
```
   {
      "code":2000,
      "msg":"密码更改成功",
      "data":{
         "username":"wangxiaoming"
      }
   }
```
_fail_  
```
   {
      "code":1,
      "msg":"没有该用户",
      "data":{}
   }
```
### 3、创建项目
* URL: http://localhost:8080/CreateProject
* method: POST
* request  
```
   {
      "projectName": "项目一",
      "projectLocation": "E:/chuangke/project1",
      "districtName": "电子信息实验楼",
      "districtRemark": "这里是监测区域的备注",
      "monitorPicture": ""(发送图片是啥)
   }
```
* response  
_success_
```
   {
      "code": 2000,
      "msg": "创建项目成功",
      "data": {
          "projectName": "项目一",
          "districtName": "电子信息实验楼",
          "districtRemark": "这里是监测区域的备注",
          "projectPicture": ""(返回图片)
      }
   }
```
_fail_
```
   {
      "code": 1,
      "msg": "创建项目失败",
      "data": {}
   }
```
### 4、创建传感器结点
* URL: http://localhost:8080/CreateSensorNode
* method: POST
* request  
```
   {
      "nodeId": "001",
      "nodeName": "我是个结点",
      "nodeUpdateFrequency": 50,
      "sensorDetail": [{
          "sensorName": "温度传感器"，
          "maxValue": 100,
          "minValue": 0,
          "switch": "on"
      }]这是个数组
   }
```
* response  
_success_  
```
   {
      "code": 2000,
      "msg": "创建节点成功",
      "data": {}
   }
```
_fail_  
```
   {
      "code": 1,
      "msg": "创建结点失败",
      "data": {}
   }
```
### 5、创建摄像头结点
* URL: http://localhost:8080/CreateCameraNode
* method: POST
* request  
```
   {
      "nodeId": "101",
      "localIP": "11.11.11.11"
   }
```
* response  
_success_  
```
   {
      "code": 2000,
      "msg": "结点创建成功",
      "data":{} (老师说创建摄像头节点先放着)
   }
```
_fail_  
```
   {
      "code": 1,
      "msg": "节点创建失败",
      "data": {}
   }
```
### 6、获取结点信息
* URL: http://localhost:8080/SeeNodeDetail
* method: POST
* request
```
   {
      "nodeId": "001",
   }
```
* response  
_success_  
```
   {
      "code": 2000,
      "msg": "OK",
      "data": {
        "nodeId": "001",
        "nodeName": "我是个结点",
        "nodeType": "传感器结点",
        "nodeUpdateFrequency": 50,
        "sensorDetail": [{
            "sensorName": "温度传感器"，
            "maxValue": 100,
            "minValue": 0,
            "switch": "on"
        }]这是个数组
      }
   }
```
_fail_
```
   {
      "code": 1,
      "msg": "fail",
      "data": {}
   }
```
### 7、添加区域
* URL: http://localhost:8080/AddDistrict
* method: POST
* request  
```
   {
      "addDistrictId": "201",
      "addDistrictName": "电子楼503",
      "addDistrictRemark": "在电子楼五楼",
      "addDistrictPicture": ""(添加的区域的图片)
   }
```
* response  
_success_
```
   {
      "code": 2000,
       "msg": "success",
       "data": {
           "addDistrictId": "201",
           "addDistrictName": "电子楼503",
           "addDistrictRemark": "在电子楼五楼",
           "addDistrictPicture": ""(添加的区域的图片)
       }
   }
```
### 8、获得已添加的项目信息
* URL: http://localhost:8080/getAddedProject
* method: GET
* request  
```
   {
      "ProjectName":"1"
   }
```
* response  
_success_
```
   {
       "code": 2000,
       "msg": "OK",
       "data": {
         "projectName": "这是返回的项目名称",
         "districtName": "这是返回的区域名称",
         "districtRemark": "这是返回的区域备注",
         "projectPicture": "https://i04picsos.sogoucdn.com/56f6e06e1bb89d57"
       }
   }
```
_fail_
```
   {
       "code": 1,
       "msg": "获取项目信息失败",
       "data": {}
   }
```
### 9、获得已添加的区域信息
* URL: http://localhost:8080/DistrictDetail
* method: GET
* request  
```
   {
      "ID":"1"
   }
```
* response  
_success_
```
   {
       "code": 2000,
       "msg": "OK",
       "data": {
         "addDistrictId": "201",
         "addDistrictName": "这是个返回的区域名",
         "addDistrictRemark": "这是返回的区域备注",
         "addDistrictPicture": "https://i04picsos.sogoucdn.com/56f6e06e1bb89d57"
       }
   }
```
_fail_
```
   {
       "code": 1,
       "msg": "获取区域信息失败",
       "data": {}
   }
```