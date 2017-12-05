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
##双向注入 在Activity的onCreate()一开始便会根据注解所填presenter的类实例化一个Presenter。并将自己注入给presenter。然后保持对presenter的引用。所以可在任意生命周期内使用getPresenter()来获取QuestionPresenter的引用。调用presenter的方法

##生命周期注入 对于比如友盟数据统计等SDK会要求生命周期统计(在所有Activity的onResume()``onPause()添加代码)。如果你想用一个顶级Activity来代理所有Activity。在这个框架里有众多类型Activity不太容易实现。
解决方式
将你需要将执行的操作注入到每个Activity的生命周期中。
先自己实现ActivityLifecycleCallbacksWrapper这个类.在里面有Activity周期方法回调。
然后再您的Application 的onCreate()方法实现
```
 registerActivityLifecycleCallbacks(new ActivityCallback());

```