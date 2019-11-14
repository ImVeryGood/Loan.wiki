**RN:项目名更换**

**1.根目录右键更改项目名**

![](https://i.imgur.com/HUIxS5m.png)

**2.打开app.json 更改name以及displayName**

`
{

  "name": "RunRunJieTiao",

  "displayName": "RunRunJieTiao"

}
`

**3.android 端**

  ** setting.gradle 更改 rootProject.name**

![](https://i.imgur.com/hBH1Qkg.png)
打开后缀.iml
![](https://i.imgur.com/PyDdGIw.png)
更改之后Rebuild

**4. ios端**

ios原生的要appdelegate里面要对应app.json的名字