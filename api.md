## 文档和功能介绍
### 一、常用功能使用说明
#### 1、播放器的所有api
* 1.1、请阅读IVideoPlayerControl
#### 2、自定义解码器
* 2.1、SDK支持自定义解码器，内部默认使用MediaPlayer解码器，Demo中内置了两套自定义解码器的使用,请参考：JkMediaPlayer\ExoMediaPlayer
```
        /**
         * 如果使用自定义解码器则必须实现setOnPlayerActionListener并返回一个多媒体解码器
         */
        mVideoPlayer.setOnPlayerActionListener(new OnPlayerEventListener() {

            @Override
            public AbstractMediaPlayer createMediaPlayer() {
                if(1==MEDIA_CORE){
                    return new JkMediaPlayer(VideoPlayerActivity.this);//IJK解码器
                }else if(2==MEDIA_CORE){
                    return new ExoMediaPlayer(VideoPlayerActivity.this);//EXO解码器
                }else{
                    return null;//返回null时,SDK内部会自动使用系统MediaPlayer解码器,自定义解码器请参考Demo中的JkMediaPlayer或ExoMediaPlayer类
                }
            }
        });
```
#### 3、自定义Controller及UI交互
##### 3.1、自定义Controller
###### 3.1.1、继承BaseController实现自己的控制器
* 3.1.1.1、若您的Controll需要支持手势交互，请继承GestureController
###### 3.1.2、设置Controller
```
        VideoController controller=new VideoController(videoPlayer.getContext());
        mVideoPlayer.setController(controller);//将控制器绑定到播放器
        //或使用SDK内置的
        mVideoPlayer.initController();
```
##### 3.2、自定义UI交互组件
* SDK提供了一套标题栏、底部控制栏、播放器状态(网络提示、播放失败)、播放完成、手势交互相应处理、Window窗口、列表模式 等UI交互组件。Controller的任意UI交互组件均支持自定义。
如需自定义请继承BaseControllerWidget，请阅读IControllerView提供的API来实现自己的交互。
```
        //添加自定义组件到控制器
        mController.addControllerWidget(IControllerView)
```
###### 3.2.1、自定义UI交互组件的使用
* 或请参考Demo中的VideoPlayerActivity类
```
        /**
         * 1、给播放器设置一个控制器
         */
        mController = new VideoController(mVideoPlayer.getContext());
        //mController.setCanTouchInPortrait(false);//竖屏状态下是否开启手势交互,内部默认允许
        //mController.showLocker(true);//横屏状态下是否启用屏幕锁功能,默认开启
        mVideoPlayer.setController(mController);//绑定控制器到播放器

        /**
         * 2、给控制器添加各UI交互组件
         */
        //给播放器控制器绑定自定义UI交互组件，也可调用initControlComponents()一键使用SDK内部提供的所有UI交互组件
        ControlToolBarView toolBarView=new ControlToolBarView(this);//标题栏，返回按钮、视频标题、功能按钮、系统时间、电池电量等组件
        toolBarView.setTarget(IVideoController.TARGET_CONTROL_TOOL);
        toolBarView.showBack(false);//是否显示返回按钮,仅限竖屏情况下，横屏模式下强制显示
        toolBarView.showMenus(true,true,true);//是否显示投屏\悬浮窗\功能等按钮，仅限竖屏情况下，横屏模式下强制不显示
        //监听标题栏的功能事件
        toolBarView.setOnToolBarActionListener(new ControlToolBarView.OnToolBarActionListener() {
            @Override
            public void onBack() {//仅当设置showBack(true)后并且竖屏情况下才会有回调到此
                Logger.d(TAG,"onBack");
                onBackPressed();
            }

            @Override
            public void onTv() {
                Logger.d(TAG,"onTv");
            }

            @Override
            public void onWindow() {
                Logger.d(TAG,"onWindow");
                startGoableWindow(null);
            }

            @Override
            public void onMenu() {
                Logger.d(TAG,"onMenu");
                showMenuDialog();
            }
        });
        ControlFunctionBarView functionBarView=new ControlFunctionBarView(this);//底部时间、seek、静音、全屏功能栏
        functionBarView.showSoundMute(true,false);//启用静音功能交互\默认不静音
        ControlGestureView gestureView=new ControlGestureView(this);//手势控制屏幕亮度、系统音量、快进、快退UI交互
        ControlCompletionView completionView=new ControlCompletionView(this);//播放完成、重试
        ControlStatusView statusView=new ControlStatusView(this);//移动网络播放提示、播放失败、试看完成
        ControlLoadingView loadingView=new ControlLoadingView(this);//加载中、开始播放
        ControWindowView windowView=new ControWindowView(this);//悬浮窗窗口播放器的窗口样式
        //将自定义交互组件添加到控制器
        mController.addControllerWidget(toolBarView,functionBarView,gestureView,completionView,statusView,loadingView,windowView);
```
###### 3.2.2、引用自定义组件对象
* 在列表跳转到Activity转场播放、开启悬浮窗后转场到Activity等场景下，需要找到此前初始化播放器时设置的自定义交互UI组件。如下所示：
```
        //1、在添加控制器时，可调用BaseController的addControllerWidget(IControllerView controllerView,String target)两参方法
        //   或在addControllerWidget之前设置Target，如：
        ControlToolBarView controlToolBarView=new ControlToolBarView(this);
        controlToolBarView.setTarget(“target”);
        //2、在需要使用此前添加的UI组件地方：
        IControllerView controllerView = controller.findControlWidgetByTag(IVideoController.TARGET_CONTROL_TOOL);
        if(null!=controllerView&&controllerView instanceof ControlToolBarView){
            ControlToolBarView controlToolBarView= (ControlToolBarView) controllerView;
            controlToolBarView.showMenus(true,true,true);
            controlToolBarView.setOnToolBarActionListener(new ControlToolBarView.OnToolBarActionListener() {
                @Override
                public void onWindow() {
                    
                }

                @Override
                public void onMenu() {
                   
                }
            });
        }
```
#### 4、全屏播放
##### 4.1、横竖屏切换
* 支持横竖屏切换播放，需在AndroidManifest中所在的Activity申明如下属性：
```
        android:configChanges="orientation|screenSize"
```
##### 4.2、直接启动全屏播放
* SDK支持在任意位置直接启动全屏播放,如：
```
        VideoPlayer videoPlayer = new VideoPlayer(this);
        videoPlayer.setBackgroundColor(Color.parseColor("#000000"));
        VideoController controller=new VideoController(videoPlayer.getContext());
        videoPlayer.setController(controller);
        /**
         * 给播放器控制器绑定需要的自定义UI交互组件
         */
        ControlToolBarView toolBarView=new ControlToolBarView(this);//标题栏，返回按钮、视频标题、功能按钮、系统时间、电池电量等组件
        ControlFunctionBarView functionBarView=new ControlFunctionBarView(this);//底部时间、seek、静音、全屏功能栏
        functionBarView.showSoundMute(true,false);//启用静音功能交互\默认不静音
        ControlStatusView statusView=new ControlStatusView(this);//移动网络播放提示、播放失败、试看完成
        ControlGestureView gestureView=new ControlGestureView(this);//手势控制屏幕亮度、系统音量、快进、快退UI交互
        ControlCompletionView completionView=new ControlCompletionView(this);//播放完成、重试
        ControlLoadingView loadingView=new ControlLoadingView(this);//加载中、开始播放
        controller.addControllerWidget(toolBarView,functionBarView,statusView,gestureView,completionView,loadingView);

        //如果适用自定义解码器则必须实现setOnPlayerActionListener并返回一个多媒体解码器
        videoPlayer.setOnPlayerActionListener(new OnPlayerEventListener() {
            /**
             * 创建一个自定义的播放器,返回null,则内部自动创建一个默认的解码器
             * @return
             */
            @Override
            public AbstractMediaPlayer createMediaPlayer() {
                return new JkMediaPlayer(MainActivity.this);
            }

            @Override
            public void onPlayerState(PlayerState state, String message) {
                Logger.d(TAG,"onPlayerState-->state:"+state+",message:"+message);
            }
        });
        videoPlayer.setLoop(false);
        videoPlayer.setProgressCallBackSpaceMilliss(300);
        videoPlayer.getController().setTitle("测试播放地址");//视频标题(默认视图控制器横屏可见)
        videoPlayer.setDataSource(MP4_URL2);//播放地址设置
        videoPlayer.startFullScreen();//开启全屏播放
        videoPlayer.playOrPause();//开始异步准备播放
```
#### 5、窗口播放
##### 5.1、Activity级别悬浮窗
* 5.1.1、Activity级别悬浮窗无需悬浮窗权限，可在任意位置启动Activity级别悬浮窗窗口播放。
```
        //startWindow支持多参传入，请阅读api。参数1：给窗口设置一个圆角，参数2：给窗口设置一个背景色
        mVideoPlayer.startWindow(ScreenUtils.getInstance().dpToPxInt(3f), Color.parseColor("#99000000"));
```
##### 5.2、全局悬浮窗
###### 5.2.1、启动全局悬浮窗播放
* 5.2.1.1、全局悬浮窗需要SYSTEM_ALERT_WINDOW权限，SDK内部会自动检测和申请SYSTEM_ALERT_WINDOW权限。可在任意位置开启悬浮窗窗口播放。
``` 
        //1、申明SYSTEM_ALERT_WINDOW权限
        <!--如您的播放器需要支持全局悬浮窗窗口播放请申明此权限-->
        <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />

        //2、开启全局悬浮窗窗口播放，startGlobalWindow支持多参传入，请阅读api。参数1：给窗口设置一个圆角，参数2：给窗口设置一个背景色
        boolean globalWindow = mVideoPlayer.startGlobalWindow(ScreenUtils.getInstance().dpToPxInt(3), Color.parseColor("#99000000"));
```
###### 5.2.2、全局悬浮窗点击事件处理
* 5.2.2.1、SDK内部提供了监听悬浮窗窗口播放器的关闭、点击回调监听器
```
        1、在Application中注册监听器
        IWindowManager.getInstance().setOnWindowActionListener(new OnWindowActionListener() {
            
            //悬浮窗扣拖动事件
            @Override
            public void onMovie(float x, float y) {

            }

            //点击了悬浮窗口播放器
            @Override
            public void onClick(BasePlayer basePlayer, Object coustomParams) {//设置的自定义参数会回调至此
                Logger.d(TAG,"onClick-->coustomParams:"+coustomParams);
                
            }

            //点击了悬浮窗口播放器的关闭按钮
            @Override
            public void onClose() {
                Logger.d(TAG,"onClose-->");
                IWindowManager.getInstance().quitGlobaWindow();//关闭悬浮窗播放器窗口
            }
        });

        2、在启动全局悬浮窗窗口播放器播放成功后，设置自定义参数(在点击悬浮窗时转场到Activity继续播放时需要)
        IWindowManager.getInstance().setCoustomParams(coustomParams);

        3、点击悬浮窗的全屏按钮后会回调至第1步的onClick中。
```
* 5.2.2.2、如果设置了setOnWindowActionListener需要在收到onClose回调后关闭悬浮窗，未设置SDK内部会自定关闭。
#### 6、多播放器同时播放
* 6.1、SDK内部默认只支持单个播放器同时播放，如需支持多播放器同时工作，需要设置允许播放器同时播放。
```
        //告诉播放器不要处理音频焦点丢失事件，播放器内部即可支持多播放器同时播放
        IVideoManager.getInstance().setInterceptTAudioFocus(false);

```
#### 更多文档和功能介绍持续更新中。。。