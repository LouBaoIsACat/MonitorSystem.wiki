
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
      "monitorPicture": ""(FormData)
   }
```
* response  
_success_
```
   {
      "code": 2000,
      "msg": "创建项目成功",
      "data": {}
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
      "X": 253,
      "Y": 325,
      "nodeUpdateFrequency": 50,
      "sensorDetail": [{
          "sensorName": "温度传感器"，
          "type": "digital",
          "selected": false,
          "id": 1,
          "status": {
              "min": 20,
              "max": 67
          },
          "value": 30
      },{
          "sensorName": "倾斜开关传感器"，
          "type": "switch",
          "selected": false,
          "id": 2,
          "status": 0,
          "value": 0
      }] // 这是个数组,digital的status是个对象，switch是数值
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
      "nodeName": "我是个摄像头结点",
      "X": 273,
      "Y": 345,
      "nodeUpdateFrequency": 50,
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
        "nodeId": 1,
        "nodeName": "这里的结点",
        "X": 100,
        "Y": 300,
        "nodeUpdateFrequency": 100,
        "sensorDetail": [
          {
             "sensorName": "烟雾传感器",
             "type": "digital",
             "selected": false,
             "id": 29,
             "status": {
               "min": 10,
               "max": 100
             },
             "value": 67
          },
          {
             "sensorName": "水银开关传感器",
             "type": "switch",
             "selected": false,
             "id": 29,
             "status": 1,
             "value": 1
          }
        ]
      }
   }
```
_fail_
```
   {
      "code": 1,
      "msg": "获取节点信息失败",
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
      "addDistrictProjectName": "项目名称"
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
       "msg": "添加区域成功",
       "data": {}
   }
```
_fail_
```
   {
      "code": 1,
      "msg": "添加区域失败",
      "data": {}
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
          "projectPicture": 
  "https://i04picsos.sogoucdn.com/56f6e06e1bb89d57",
          "AddedNodeList": [
             {
                "nodeId": 1,
                "nodeName": "这里的结点",
                "X": 100,
                "Y": 300,
                "nodeUpdateFrequency": 100,
                "sensorDetail": [
                   {
                       "sensorName": "烟雾传感器",
                       "type": "digital",
                       "selected": false,
                       "id": 29,
                       "status": {
                          "min": 10,
                          "max": 45
                       },
                       "value": 1
                   },
                   {
                       "sensorName": "水银开关传感器",
                       "type": "switch",
                       "selected": false,
                       "id": 29,
                       "status": 1,
                       "value": 1
                   }
                ]
             },
             {
                "nodeId": 2,
                "nodeName": "结点2",
                "X": 400,
                "Y": 200,
                "nodeUpdateFrequency": 100,
                "sensorDetail": [
                   {
                       "sensorName": "烟雾传感器",
                       "type": "digital",
                       "selected": false,
                       "id": 29,
                       "status": {
                          "min": 34,
                          "max": 76
                       },
                       "value": 1
                   },
                   {
                       "sensorName": "水银开关传感器",
                       "type": "switch",
                       "selected": false,
                       "id": 29,
                       "status": 1,
                       "value": 1
                    }
                ]
             }
          ],
          "AddedDsitrictList": [
             {
                "addDistrictId": "D1",
                "addDistrictName": "303室",
                "addDistrictRemark": "电子楼303室",
                "addDistrictPicture": "https://i04picsos.sogoucdn.com/56f6e06e1bb89d57"
             },
             {
                "addDistrictId": "D2",
                "addDistrictName": "304室",
                "addDistrictRemark": "电子楼304室",
                "addDistrictPicture": "https://i04picsos.sogoucdn.com/56f6e06e1bb89d57"
             }
          ]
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
* URL: http://localhost:8080/GetDistrictDetail
* method: GET
* request  
```
   {
      "districtId":"1"
   }
```
* response  
_success_
```
   {
       "code": 2000,
       "msg": "OK",
       "data": {
          "AddedDistrictName": "101单元",
          "AddedDistrictProjectName": "电子楼",
          "AddedDistrictRemark": "这是101单元监控区域",
          "AddedDistrictPicture": "https://i04picsos.sogoucdn.com/56f6e06e1bb89d57",
          "AddedNodeList": [
             {
                "nodeId": "101",
                "nodeName": "第一节点",
                "X": 240,
                "Y": 370,
                "nodeUpdateFrequency": 20,
                "sensorDetail": [
                   {
                      "sensorName": "水银开关传感器",
                      "type": "switch",
                      "id": 3,
                      "status": 1,
                      "value": 1
                   },
                   {
                       "sensorName": "温度传感器",
                       "type": "digital",
                       "id": 4,
                       "status": {
                          "min": 20,
                          "max": 100
                       },
                       "value": 1
                    }
                 ]
             },
             {
                "nodeId": "102",
                "nodeName": "第二节点",
                "X": 120,
                "Y": 421,
                "nodeUpdateFrequency": 20,
                "sensorDetail": [
                   {
                      "sensorName": "水银开关传感器",
                      "type": "switch",
                      "id": 3,
                      "status": 1,
                      "value": 1
                   },
                   {
                      "sensorName": "温度传感器",
                      "type": "digital",
                      "id": 4,
                      "status": {
                         "min": 20,
                         "max": 100
                      },
                      "value": 1
                   }
                ]
             }
          ]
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
### 10、删除项目已添加的节点
* URL: http://localhost:8080/DeleteNode
* method: POST
* request  
```
   {  
      "nodeId": "01"
   }
```
*response
_success_
```
   {
      "code": 2000,
      "msg": "删除节点成功",
      "data": {}
   }
```
_fail_
```
   {
      "code": 1,
      "msg": "删除节点失败",
      "data": {}
   }
```
### 11、删除区域已添加的节点
* URL: http://localhost:8080/DeleteDistrictAddedNode
* method: POST
* request  
```
   {  
      "nodeId": "01",
      "districtId": "101"
   }
```
*response
_success_
```
   {
      "code": 2000,
      "msg": "删除节点成功",
      "data": {}
   }
```
_fail_
```
   {
      "code": 1,
      "msg": "删除节点失败",
      "data": {}
   }
```