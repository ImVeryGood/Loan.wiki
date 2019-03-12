# react-native 组件传值

state 和 props 主要的区别在于 props 是不可变的，而 state 可以根据与用户交互来改变。这就是为什么有些容器组件需要定义 state 来更新和修改数据。 而子组件只能通过 props 来传递数据。

## 1.父子顺传
## 1.1父传子，通过props
  **.父控件提供属性**

    <FatherComponet name="xmg" />
    <SonCompoent name={this.props.name}/>

 **.子控件获取属性**

      this.props.name

使用props代码示例

      // 子组件
    class  SonCompoent extends Component{

        render() {
            return (
                <View style={styles.sonViewStyle}>
                          <Text style={{fontSize:20}}>{this.props.name}的baby</Text>
                </View>
            );
        };
    }

    // 父组件
    class FatherComponet extends Component {

        render() {
            return (
                <View style={{flex:1,alignItems:'center'}}>
                        <SonCompoent  name={this.props.name}/>
                </View>
            );
        }
    }

    // 主组件
    export default class ReactDemo extends Component {
        render() {
            return (
                <FatherComponet name="xmg" />
            );
        }
    }

## 1.2父传子，通过ref

* 定义ref

`<SonCompoent ref="son" />`

* 获取子组件，执行指定方法，方法参数中传值

`this.refs.son.receiveMoney(1000);`

* 使用ref代码示例.

如下：

    class  SonCompoent extends Component{
        constructor(props){
            super(props);
            this.state = {
                money:0
            }
        }
    receiveMoney(money){
            this.setState({
                money:money
                });
            }
    render() {
            return (
                    <View style={styles.sonViewStyle}>
                    <Text>总共收到{this.state.money}生活费</Text>
                </View>
            );
        };
    }

    class FatherComponet extends Component {
        render() {
            return (
                <View style={{flex:1,alignItems:'center'}}>
                     <Text style={{marginTop:100}} onPress={()=>{
                        this.refs.son.receiveMoney(1000);
                    }}>发生活费</Text>
                    <SonCompoent ref="son" />
                </View>
            );
        }
    }
