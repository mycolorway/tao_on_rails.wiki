## 什么是Tao？

`Tao`是中文“道”的英文单词，可以理解为我们团队的“前端之道”、“工程之道”或者“产品之道”，反映了我们做产品的方法与态度。

`Tao on Rails`本质上是[Ruby on Rails](http://rubyonrails.org/)在前端模块化方面的补充，填补了Rails在大型SasS软件前端模块化需求上的空白。所以`Tao on Rails`的开发模式跟传统的Rails基本上是一样的：前端脚本只负责交互行为，交互行为会产生remote link/form请求，服务器端处理数据、渲染模版，然后通过SJR响应更新页面或者局部的状态。

## UI的模块化：Tao Component

Rails的UI模块可以抽象为下图所示的模型：

![Rails UI Component](http://onijcmehl.bkt.clouddn.com/tao/rails-ui-component.png)

在传统的Rails开发流程中，通常会通过partial模版来实现模版共享，但是partial模版并不能满足大型SaaS软件对模块化的需求；另一方面也许是为了给开发者最大的自由度，Rails官方并没有推荐的方式实现前端交互的模块化，于是在大型SaaS软件中，随着时间的推移，前端交互脚本经常会变的越来越混乱、难以维护和扩展。

`Tao on Rails`在服务器端提供了一个Component基础类[TaoOnRails::Components::Base](https://github.com/mycolorway/tao_on_rails/blob/v0.7.2/lib/tao_on_rails/components/base.rb)，这个基础可以为子类提供这些功能：

* 在ActionView加载之后动态的定义Component对应的view helper方法，这个helper是渲染Component的入口；
* 提供默认的渲染逻辑（如果找到对应的partial就渲染partial，如果没有就渲染默认的Custom Element容器）；
* 可以根据需要定义attribute或者helper method，成为类似Presenter的角色，将原来杂乱的view helper有序的组织起来。

`Tao on Rails`在客户端也提供了一个Component基础类[Tao.Component](https://github.com/mycolorway/tao_on_rails/blob/v0.7.2/lib/assets/javascripts/tao/component.coffee)，这个类其实是`HTMLElement` 的子类，它封装了[Custom Elements V1](https://developers.google.com/web/fundamentals/getting-started/primers/customelements)的很多接口，方便我们基于Custom Elements V1来实现前端交互的模块化。

## 非UI的模块化：Tao Module

在开发Tao Component过程中，有时候需要抽象一些非UI模块来实现特定的功能。比如，[tao_popover](https://github.com/mycolorway/tao_popover)组件需要一个[Direction](https://github.com/mycolorway/tao_popover/blob/master/lib/assets/javascripts/tao_popover/direction.coffee)模块来计算popover出现的方向，然后用[Position](https://github.com/mycolorway/tao_popover/blob/master/lib/assets/javascripts/tao_popover/position.coffee)模块来计算popover出现的具体位置。

`Tao on Rails`在客户端提供了一个Module基础类[TaoModule](https://github.com/mycolorway/tao_on_rails/blob/v0.7.2/lib/assets/javascripts/tao/module.coffee)，这个基础类可以为子类提供这些功能：

* Mixin接口
* Events接口
* Property/Option定义接口

## Tao Page

在`Tao on Rails`里，Page也是一种特殊的Component。每个页面的内容都会放到一个Custom Element里面，这个Custom Element继承自Tao.Page，而Tao.Page又是继承自Tao.Component的。

Tao on Rails提倡尽量把页面的逻辑抽象到Component里面，通常Tao Page里面的交互逻辑是很少的，只需要处理页面里Components之间的通信。

## Tao Application




