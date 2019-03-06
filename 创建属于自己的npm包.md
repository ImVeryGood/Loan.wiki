# 创建自己的react-native组件并上传到npm

1.安装[react-native-create-library](https://github.com/frostney/react-native-create-library)用于创建自己的组件库

    npm install -g react-native-create-library

2.创建组件库
    react-native-create-library 组件库名
执行完成之后会生成一个 组件库名的文件，打开里面会有android，ios 文件夹

3.编写原生代码

4.发布

    首次发布 
      npm publish
    
    更新发布：
      npm version <update_type>
      npm publish