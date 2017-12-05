![](http://yangchaojiang.cn/img/lifecycle-states.png)

```
@RequiresPresenter(MainPresenter::class)
class MainActivity : AacActivity<MainPresenter>() {
    override fun getContentLayoutId(): Int = R.layout.activity_main

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        MyMessageNotification.notify(this, "测试", 1)
        .......省略代码
    }
    
}
```