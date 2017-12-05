![](http://yangchaojiang.cn/img/lifecycle-states.png)


最基本的双向注入Activity与Fragment。无任何其他任何功能。建议使用AacActivity。

kotlin
```
@RequiresPresenter(MainPresenter::class)
class MainActivity : AacActivity<MainPresenter>() {
....省略代码
}
```
java
```
@RequiresPresenter(MainPresenter.class)
publicclass MainActivity extends AacActivity<MainPresenter>() {
....省略代码
}
```