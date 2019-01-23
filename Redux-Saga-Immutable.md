                            #   Redux+Saga+Immutable
主要是学习Redux+Saga+Immutable的结合使用
## Redux
redux简介：
redux 是一个应用架构。其设计理念：所有的数据放在 store 里管理，一个组件改变了store中的内容，其他组件就会感知到store的这个变化，从而直接从store中获取数据来进行更新。
Redux:
   ## 使用React-Redux来传递数据
**使用步骤：**
    1. 安装

     `
       npm install --save react-redux

       同时也需要安装 redux 模块：
       npm install --save redux`

 2. 分别创建 action,reducer,store包，
   结构如下：

       ![目录](https://github.com/ImVeryGood/Loan/blob/master/img/mulu.png)

 reducer.js


         const defaultState = {
               ...
           }

         export default (state = defaultState, action) => {
         switch (action.type) {
                 ...
                 default:
                   return state;
          }
        }

store.js

          import { createStore } from 'redux';
          import reducer from './reducer';

          const store = createStore(reducer)

          export default store;

3.在入口文件中引入Provider组件，作为顶层App的分发点，在相关的页面组件中使用connect进行组件跟redux的store进行连接
入口文件：App.js

            import React, { Component } from "react";
            import { Provider } from "react-redux";
            import store from "./src/redux/store/ConfigStore";

            type Props = {};
            export default class App extends Component<Props> {
              render() {
                return (
                  <Provider store={store}>
                    <App />
                  </Provider>
                );
              }
            }

           
4.在页面中使用与store简历连接

          import {connect} from 'react-redux';
          ...
          class App extends Component {
              render() {
                  ...
              }
          }
          const mapStateToProps = state => {
            return {
                     ...
                  };
          };

          const mapDispatchToProps = dispatch => ({});

          module.exports = connect(
            mapStateToProps,
            mapDispatchToProps
          )(App);

         