# TBActionButton Class Reference

&nbsp;&nbsp;**Inherits from** UIButton  
&nbsp;&nbsp;**Declared in** TBActionButton.h<br />  
TBActionButton.m  

## Overview

可定制风格和圆角的按钮

## Tasks

### 

[&nbsp;&nbsp;handler](#//api/name/handler) *property* 

[&nbsp;&nbsp;animation](#//api/name/animation) *property* 

[&nbsp;&nbsp;behindColorView](#//api/name/behindColorView) *property* 

## Properties

<a name="//api/name/animation" title="animation"></a>
### animation

点击按钮后 <a href="../Classes/TBActionSheet.html">TBActionSheet</a> 的自定义关闭动画

`@property (nonatomic, nullable, strong) TBActionSheetAnimation animation`

#### Discussion
点击按钮后 <a href="../Classes/TBActionSheet.html">TBActionSheet</a> 的自定义关闭动画

#### Declared In
* `TBActionButton.h`

<a name="//api/name/behindColorView" title="behindColorView"></a>
### behindColorView

位于按钮后面的调节颜色的图层，在没有 <code>normalColor</code> 或 <code>highlightedColor</code> 时使用 ambientColor 替代

`@property (weak, nonatomic) UIView *behindColorView`

#### Discussion
位于按钮后面的调节颜色的图层，在没有 <code>normalColor</code> 或 <code>highlightedColor</code> 时使用 ambientColor 替代

#### Declared In
* `TBActionButton.h`

<a name="//api/name/handler" title="handler"></a>
### handler

点击按钮后的响应回调

`@property (nonatomic, nullable, strong, readonly) TBActionButtonHandler handler`

#### Discussion
点击按钮后的响应回调

#### Declared In
* `TBActionButton.h`
