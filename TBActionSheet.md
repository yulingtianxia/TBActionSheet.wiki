# TBActionSheet Class Reference

&nbsp;&nbsp;**Inherits from** UIView  
&nbsp;&nbsp;**Declared in** TBActionSheet.h<br />  
TBActionSheet.m  

## Tasks

### Other Methods

[&nbsp;&nbsp;previousKeyWindow](#//api/name/previousKeyWindow) *property* 

[&nbsp;&nbsp;customViewIndex](#//api/name/customViewIndex) *property* 

[&nbsp;&nbsp;visible](#//api/name/visible) *property* 

[&ndash;&nbsp;show](#//api/name/show)  

[&ndash;&nbsp;showWithAnimation:](#//api/name/showWithAnimation:)  

[&ndash;&nbsp;showInView:](#//api/name/showInView:)  

[&nbsp;&nbsp;closeAnimation](#//api/name/closeAnimation) *property* 

[&ndash;&nbsp;close](#//api/name/close)  

[&ndash;&nbsp;closeWithAnimation:](#//api/name/closeWithAnimation:)  

[&nbsp;&nbsp;buttonHeight](#//api/name/buttonHeight) *property* 

[&nbsp;&nbsp;offsetY](#//api/name/offsetY) *property* 

[&nbsp;&nbsp;titleLabel](#//api/name/titleLabel) *property* 

[&nbsp;&nbsp;messageLabel](#//api/name/messageLabel) *property* 

[&nbsp;&nbsp;tintColor](#//api/name/tintColor) *property* 

[&nbsp;&nbsp;destructiveButtonColor](#//api/name/destructiveButtonColor) *property* 

[&nbsp;&nbsp;cancelButtonColor](#//api/name/cancelButtonColor) *property* 

[&nbsp;&nbsp;separatorColor](#//api/name/separatorColor) *property* 

[&nbsp;&nbsp;buttonFont](#//api/name/buttonFont) *property* 

[&nbsp;&nbsp;sheetWidth](#//api/name/sheetWidth) *property* 

[&nbsp;&nbsp;backgroundTransparentEnabled](#//api/name/backgroundTransparentEnabled) *property* 

[&nbsp;&nbsp;backgroundTouchClosureEnabled](#//api/name/backgroundTouchClosureEnabled) *property* 

[&nbsp;&nbsp;blurEffectEnabled](#//api/name/blurEffectEnabled) *property* 

[&nbsp;&nbsp;rectCornerRadius](#//api/name/rectCornerRadius) *property* 

[&nbsp;&nbsp;ambientColor](#//api/name/ambientColor) *property* 

[&nbsp;&nbsp;customView](#//api/name/customView) *property* 

[&nbsp;&nbsp;animationDuration](#//api/name/animationDuration) *property* 

[&nbsp;&nbsp;animationDampingRatio](#//api/name/animationDampingRatio) *property* 

[&nbsp;&nbsp;animationVelocity](#//api/name/animationVelocity) *property* 

[&nbsp;&nbsp;supportedInterfaceOrientations](#//api/name/supportedInterfaceOrientations) *property* 

[&nbsp;&nbsp;windowLevel](#//api/name/windowLevel) *property* 

[&nbsp;&nbsp;bigFragment](#//api/name/bigFragment) *property* 

[&nbsp;&nbsp;smallFragment](#//api/name/smallFragment) *property* 

[&nbsp;&nbsp;headerVerticalSpace](#//api/name/headerVerticalSpace) *property* 

[&nbsp;&nbsp;scrollEnabled](#//api/name/scrollEnabled) *property* 

[&ndash;&nbsp;setupLayout](#//api/name/setupLayout)  

[&ndash;&nbsp;setupStyle](#//api/name/setupStyle)  

[&ndash;&nbsp;updateContainerFrame](#//api/name/updateContainerFrame)  

### Other Methods

[&ndash;&nbsp;setupNewWindow](#//api/name/setupNewWindow)  

[&ndash;&nbsp;buttonTapped:](#//api/name/buttonTapped:)  

[&ndash;&nbsp;screenShotRect:](#//api/name/screenShotRect:)  

[&ndash;&nbsp;cutFromImage:inRect:](#//api/name/cutFromImage:inRect:)  

## Properties

<a name="//api/name/ambientColor" title="ambientColor"></a>
### ambientColor

ActionSheet 的环境色

`@property (nonatomic, strong) UIColor *ambientColor`

#### Discussion
ActionSheet 的环境色

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/animationDampingRatio" title="animationDampingRatio"></a>
### animationDampingRatio

默认动画的动画弹簧效果衰弱比例，值为 1 时无摆动，值越接近 0 摆动越大

`@property (nonatomic, assign) CGFloat animationDampingRatio`

#### Discussion
默认动画的动画弹簧效果衰弱比例，值为 1 时无摆动，值越接近 0 摆动越大

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/animationDuration" title="animationDuration"></a>
### animationDuration

默认动画的持续时长

`@property (nonatomic, assign) NSTimeInterval animationDuration`

#### Discussion
默认动画的持续时长

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/animationVelocity" title="animationVelocity"></a>
### animationVelocity

默认动画的动画弹簧效果初速度。如果动画总距离为 200 点，想让初速度为每秒 100 点，那么将值设为 0.5

`@property (nonatomic, assign) CGFloat animationVelocity`

#### Discussion
默认动画的动画弹簧效果初速度。如果动画总距离为 200 点，想让初速度为每秒 100 点，那么将值设为 0.5

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/backgroundTouchClosureEnabled" title="backgroundTouchClosureEnabled"></a>
### backgroundTouchClosureEnabled

是否点击背景后关闭 ActionSheet

`@property (nonatomic, getter=isBackgroundTouchClosureEnabled) BOOL backgroundTouchClosureEnabled`

#### Discussion
是否点击背景后关闭 ActionSheet

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/backgroundTransparentEnabled" title="backgroundTransparentEnabled"></a>
### backgroundTransparentEnabled

是否让 ActionSheet 背景透明

`@property (nonatomic, getter=isBackgroundTransparentEnabled) BOOL backgroundTransparentEnabled`

#### Discussion
是否让 ActionSheet 背景透明

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/bigFragment" title="bigFragment"></a>
### bigFragment

按钮之间的大间隙，default = 8。

`@property (nonatomic) CGFloat bigFragment`

#### Discussion
按钮之间的大间隙，default = 8。

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/blurEffectEnabled" title="blurEffectEnabled"></a>
### blurEffectEnabled

是否启用毛玻璃效果

`@property (nonatomic, getter=isBlurEffectEnabled) BOOL blurEffectEnabled`

#### Discussion
是否启用毛玻璃效果

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/buttonFont" title="buttonFont"></a>
### buttonFont

按钮字体

`@property (nonatomic, strong) UIFont *buttonFont`

#### Discussion
按钮字体

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/buttonHeight" title="buttonHeight"></a>
### buttonHeight

按钮高度

`@property (nonatomic) CGFloat buttonHeight`

#### Discussion
按钮高度

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/cancelButtonColor" title="cancelButtonColor"></a>
### cancelButtonColor

Cancel 按钮文字颜色

`@property (nonatomic, strong) UIColor *cancelButtonColor`

#### Discussion
Cancel 按钮文字颜色

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/closeAnimation" title="closeAnimation"></a>
### closeAnimation

关闭动画，不设置则为默认动画。
NOTE: 设置 nil 是无效的。

`@property (nonatomic, strong) TBActionSheetAnimation closeAnimation`

#### Discussion
关闭动画，不设置则为默认动画。
NOTE: 设置 nil 是无效的。

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/customView" title="customView"></a>
### customView

自定义视图

`@property (nonatomic, strong, nullable) UIView *customView`

#### Discussion
自定义视图

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/customViewIndex" title="customViewIndex"></a>
### customViewIndex

自定义视图在按钮中插入的 Index，值在 [0&hellip;numberOfButtons] 之间。如果 <a href="#//api/name/customView">customView</a> 为 nil，则 customViewIndex 值为 -1

`@property (nonatomic) NSInteger customViewIndex`

#### Discussion
自定义视图在按钮中插入的 Index，值在 [0&hellip;numberOfButtons] 之间。如果 <a href="#//api/name/customView">customView</a> 为 nil，则 customViewIndex 值为 -1

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/destructiveButtonColor" title="destructiveButtonColor"></a>
### destructiveButtonColor

Destructive 按钮文字颜色

`@property (nonatomic, strong) UIColor *destructiveButtonColor`

#### Discussion
Destructive 按钮文字颜色

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/headerVerticalSpace" title="headerVerticalSpace"></a>
### headerVerticalSpace

header 文字的纵向留白

`@property (nonatomic) CGFloat headerVerticalSpace`

#### Discussion
header 文字的纵向留白

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/messageLabel" title="messageLabel"></a>
### messageLabel

Message UILabel

`@property (nonatomic, strong, nullable, readonly) UILabel *messageLabel`

#### Discussion
Message UILabel

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/offsetY" title="offsetY"></a>
### offsetY

actionsheet下方的 y 轴位移，向下为正，非负值无效，默认值为 -8

`@property (nonatomic) CGFloat offsetY`

#### Discussion
actionsheet下方的 y 轴位移，向下为正，非负值无效，默认值为 -8

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/previousKeyWindow" title="previousKeyWindow"></a>
### previousKeyWindow

标记藏于 ActionSheet 下面的 UIWindow

`@property (weak, nonatomic, readonly) UIWindow *previousKeyWindow`

#### Discussion
标记藏于 ActionSheet 下面的 UIWindow

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/rectCornerRadius" title="rectCornerRadius"></a>
### rectCornerRadius

矩形圆角半径

`@property (nonatomic, assign) CGFloat rectCornerRadius`

#### Discussion
矩形圆角半径

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/scrollEnabled" title="scrollEnabled"></a>
### scrollEnabled

ActionSheet 内容超出屏幕后是否开启滚动，默认为 YES

`@property (nonatomic, assign, getter=isScrollEnabled) BOOL scrollEnabled`

#### Discussion
ActionSheet 内容超出屏幕后是否开启滚动，默认为 YES

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/separatorColor" title="separatorColor"></a>
### separatorColor

分割线颜色

`@property (nonatomic, strong) UIColor *separatorColor`

#### Discussion
分割线颜色

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/sheetWidth" title="sheetWidth"></a>
### sheetWidth

sheet 的宽度，也就是按钮宽度

`@property (nonatomic) CGFloat sheetWidth`

#### Discussion
sheet 的宽度，也就是按钮宽度

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/smallFragment" title="smallFragment"></a>
### smallFragment

按钮之间的小间隙，default = 0.5

`@property (nonatomic) CGFloat smallFragment`

#### Discussion
按钮之间的小间隙，default = 0.5

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/supportedInterfaceOrientations" title="supportedInterfaceOrientations"></a>
### supportedInterfaceOrientations

支持的朝向

`@property (nonatomic, assign) UIInterfaceOrientationMask supportedInterfaceOrientations`

#### Discussion
支持的朝向

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/tintColor" title="tintColor"></a>
### tintColor

文字颜色

`@property (nonatomic, strong) UIColor *tintColor`

#### Discussion
文字颜色

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/titleLabel" title="titleLabel"></a>
### titleLabel

标题 UILabel

`@property (nonatomic, strong, nullable, readonly) UILabel *titleLabel`

#### Discussion
标题 UILabel

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/visible" title="visible"></a>
### visible

是否可见

`@property (nonatomic, readonly, getter=isVisible) BOOL visible`

#### Discussion
是否可见

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/windowLevel" title="windowLevel"></a>
### windowLevel

default = UIWindowLevelStatusBar + 100

`@property (nonatomic) UIWindowLevel windowLevel`

#### Discussion
default = UIWindowLevelStatusBar + 100

#### Declared In
* `TBActionSheet.h`

<a title="Instance Methods" name="instance_methods"></a>
## Instance Methods

<a name="//api/name/buttonTapped:" title="buttonTapped:"></a>
### buttonTapped:

按钮点击事件，不要直接调用

`- (void)buttonTapped:(TBActionButton *)*sender*`

#### Parameters

*sender*  
&nbsp;&nbsp;&nbsp;点击的按钮对象  

#### Discussion
按钮点击事件，不要直接调用

#### Declared In
* `TBActionSheet.m`

<a name="//api/name/close" title="close"></a>
### close

关闭 ActionSheet 的方法

`- (void)close`

#### Discussion
关闭 ActionSheet 的方法

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/closeWithAnimation:" title="closeWithAnimation:"></a>
### closeWithAnimation:

使用自定义动画关闭 ActionSheet

`- (void)closeWithAnimation:(nullable TBActionSheetAnimation)*animation*`

#### Parameters

*animation*  
&nbsp;&nbsp;&nbsp;自定义动画，传 nil 则等价于 <a href="#//api/name/close">close</a> 方法，使用 closeAnimation。  

#### Discussion
使用自定义动画关闭 ActionSheet

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/cutFromImage:inRect:" title="cutFromImage:inRect:"></a>
### cutFromImage:inRect:

从图片中切图

`- (UIImage *)cutFromImage:(UIImage *)*image* inRect:(CGRect)*rect*`

#### Parameters

*image*  
&nbsp;&nbsp;&nbsp;要被切的图片  

*rect*  
&nbsp;&nbsp;&nbsp;这里可以设置想要截图的区域  

#### Return Value
截图

#### Discussion
从图片中切图

#### Declared In
* `TBActionSheet.m`

<a name="//api/name/screenShotRect:" title="screenShotRect:"></a>
### screenShotRect:

从区域截屏

`- (UIImage *)screenShotRect:(CGRect)*aRect*`

#### Parameters

*aRect*  
&nbsp;&nbsp;&nbsp;区域  

#### Return Value
截取的图片

#### Discussion
从区域截屏

#### Declared In
* `TBActionSheet.m`

<a name="//api/name/setupLayout" title="setupLayout"></a>
### setupLayout

设置布局

`- (void)setupLayout`

#### Discussion
设置布局

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/setupNewWindow" title="setupNewWindow"></a>
### setupNewWindow

设定新的 UIWindow，并将 TBActionSheet 附加在上面

`- (void)setupNewWindow`

#### Discussion
设定新的 UIWindow，并将 TBActionSheet 附加在上面

#### Declared In
* `TBActionSheet.m`

<a name="//api/name/setupStyle" title="setupStyle"></a>
### setupStyle

设置毛玻璃效果、圆角、背景颜色等风格

`- (void)setupStyle`

#### Discussion
设置毛玻璃效果、圆角、背景颜色等风格

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/show" title="show"></a>
### show

显示 ActionSheet

`- (void)show`

#### Discussion
显示 ActionSheet

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/showInView:" title="showInView:"></a>
### showInView:

显示 ActionSheet，已废弃

`- (void)showInView:(nullable UIView *)*view*`

#### Parameters

*view*  
&nbsp;&nbsp;&nbsp;此参数直接传 nil  

#### Discussion
显示 ActionSheet，已废弃

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/showWithAnimation:" title="showWithAnimation:"></a>
### showWithAnimation:

使用自定义动画显示 ActionSheet

`- (void)showWithAnimation:(nullable TBActionSheetAnimation)*animation*`

#### Parameters

*animation*  
&nbsp;&nbsp;&nbsp;自定义动画，传 nil 则等价于 <a href="#//api/name/show">show</a> 方法，使用默认动画。  

#### Discussion
使用自定义动画显示 ActionSheet

#### Declared In
* `TBActionSheet.h`

<a name="//api/name/updateContainerFrame" title="updateContainerFrame"></a>
### updateContainerFrame

更新容器展示在屏幕上的 frame

`- (void)updateContainerFrame`

#### Discussion
更新容器展示在屏幕上的 frame

#### Declared In
* `TBActionSheet.h`

