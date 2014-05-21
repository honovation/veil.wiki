**sudo veil up**

veil是个shell脚本，有几个function，还有就是初始化环境，再就是各种命令的switch

如果第一个参数是":xxx/xxx"这样的，VEIL_SERVER就会变成指定的这个，否则就是development
```shell
if [[ $1 == :* ]] ; then
COLON_VEIL_SERVER=$1
shift
export VEIL_SERVER=${COLON_VEIL_SERVER:1}
else
if [ -z "$VEIL_SERVER" ] ; then
export VEIL_SERVER=development
fi
fi
```
development和test环境不让python生成字节码
```shell
if [[ "$VEIL_SERVER" == "development" || "$VEIL_SERVER" == "test" ]] ; then
export PYTHONDONTWRITEBYTECODE=True
fi
```
创建几个环境变量，VEIL_HOME是项目的目录，VEIL_FRAMEWORK_HOME是Veil框架的目录，BIN_DIR是可执行文件veil的目录
```shell
if [ -z "$VEIL_HOME" ] ; then
export VEIL_HOME=$(pwd)
fi
if [ ! -d $VEIL_HOME/env/bin ] ; then
if [[ ("$1" != "deploy") && ("$1" != "scaffold") && ("$1" != "init") ]] ; then
echo "VEIL_HOME is invalid"
exit 1
fi
fi
if [ -z `readlink $0` ] ; then
BIN_DIR=$(cd `dirname $0` && pwd)
else
BIN_DIR=$(dirname $(readlink $0))
fi
export VEIL_FRAMEWORK_HOME=$(dirname $BIN_DIR)
```
启动virtualenv，以后执行的命令都在virtualenv中进行
```shell
if [ -f $VEIL_HOME/env/bin/activate ] ; then
source $VEIL_HOME/env/bin/activate
fi
```

执行`veil up`的时候还会再一次把VEIL_HOME以及VEIL_FRAMEWORK_HOME中的pyc文件再删除一次。其实执行`veil up`会被转去执行`veil server supervisor up $@`，这条命令又一次来到了veil中，switch中的shift会一个个把参数去掉，那么这条命令实际又被转去switch匹配server，没有匹配到，默认是`python -m veil "$@"`， `python -m`是执行一个module， 那么在src中找到veil这个module所在的地方，在src目录下的veil就是这个module（有`__init__.py`文件），此时python会去找module下的__main__.py开始执行，这个文件中就一个方法，execute_script,参数是传入参数列表中从第二个开始到最后。veil脚本最终传入的参数是“server supervisor up”, `__main__.py`拿到的参数列表是：`['/home/dejavu/Projects/veil/src/veil/__main__.py', 'server', 'supervisor', 'up']`， 所以从第二个开始用。

veil中有很多programs，这些都是一个个的程序，不一定是python，有可能时postgresql， redis等等，这些进程都是用supervisor来管理的，所以veil up实际是让supervisor启动配置文件中的programs。

有个地方需要注意，python中的全局变量，不单单是这个py文件中的全局可见，实际是这个python进程运行时中的全局可见，当然会被module隔离开来，在veil脚本中，最后是通过执行`python -m xxx`，也就是说这个python启动起来的一个运行时都能共享这些全局变量，有时候看到这里访问一下，那里访问一下，不免感觉奇怪（或者只有我认识不足？），现在应该熟悉这种认识，可能以前写的脚本都不够“大”， 没有拆分成这么细和模块化，这种感觉不强烈。

继续看execute_script， 实现中，如果VEIL_ENV_TYPE是development或者test，就需要记录依赖，这个以后再说，先看下VEIL_ENV_TYPE这个是怎么回事。进入execute_script后发现这个函数所在的py文件依赖了一些别的module，VEIL_ENV_TYPE也就是在这些module中被定义的，转到VEIL_ENV_TYPE的定义后可以发现它是VEIL_ENV被分割开的一部分，那么VEIL_ENV是什么？在veil_const中可以看到VEIL_ENV是VEIL_SERVER的一部分或者就是VEIL_SERVER, 如果你的大脑堆栈能力还强的话，应该可以记住VEIL_SERVER这个环境变量是一开始veil脚本export的，有这么几种可能的值，假设我们的这个项目叫foobar，VEIL_SERVER有可能是development、test、：foobar-public/web、foobar-staging/db等等，最后两种很特殊，是生产环境、staging环境某一台逻辑server的标示：foobar是项目名字，public表示生产环境，web表示这是做web的server，这里的server是逻辑上的，当然也有可能逻辑与物理server一一对应，但现在完全/不完全虚拟化都很成熟，多个server放在一起能更好服务和降低成本。好了，VEIL_ENV就有可能是development、test、foobar-public、foobar-staging这样的值。server的name就是"@"（表示本机）或者刚刚看到的“db”、“web”。那么VEIL_ENV的概念有了，VEIL_ENV_TYPE就应该很清楚了，对于看起来比较特殊的那些，type就是“-”后面的那个，比如"public"、“staging”、“uat”什么的，具体根据配置文件来定，development和test既是type又是env，其实这才是最特殊的地方——不一致。

这里说得有点多，但仍然不完全，软件产品就是这样的，不知道该从哪里开始说起，因为软件是模块化的，某个地方有可能依赖了别的地方，又有可能被别的地方依赖，只有找些“入口”，慢慢就会“走通”这个系统。

import_script_handlers是个比较复杂的地方，因为要动态import一些package，刚刚看到进入这个函数的参数是['server', 'supervisor', 'up'],这里已经转换成了unicode，为了向python3迁移，veil和它服务的项目都约定使用了unicode。这里猜测了很多module的名字，比如上例，可能的名字是：`['server.supervisor.up', 'server.supervisor', 'server', 'veil.server.supervisor.up', 'veil.server.supervisor', 'veil.server']`, 下面就import这些，如果出错就忽略，因为本来就是在猜吗，但肯定能包含。buildin的__import__如果出错，再执行一下find_module_loader_without_import， 但如果在这里能import但不能通过`__import__`来做，就有问题了，所以这种异常不处理。通过命令行这样传入的一些package已经被import后，veil会把其他的componment给import。

publish process-setup event, 这个暂时没太大作用，有个地方把builtin中加入了ugettext方法，做i18n

正式开始执行，我们其实需要执行的是veil.server.supervisor.up，这个up被标记在了某个python方法上，在veil.server.supervisor中，而这种module到script handler的映射被放在script_handlers这个变量中，这是什么时候放进去的呢？可以打开supervisor_lanucher.py这个文件看一下有个方法被标记了@script('up')，对于这种装饰会在import这个module的时候就执行，而且script这个function返回了Decorator的实例，有“@”的时候会调用一下，把紧挨着的function当做参数传给script，里面可以加一些自己的处理，就算是装饰了。此处是把当前component的名字作为key， handler作为value放到字典script_handlers中了。

装饰是在python的module被import的时候进行的，但这个import是veil来做的，这里要扯出component的概念，这是veil核心概念，可能一次不容易讲清楚。

还是拿这个例子来讲，看veil.server.supervisor这个package，有个__init__.py文件，打开它：
```python
import veil_component
with veil_component.init_component(__name__):
from .supervisorctl import supervisorctl
from .supervisorctl import is_supervisord_running
from .supervisor_installer import supervisor_resource
__all__ = [
supervisorctl.__name__,
is_supervisord_running.__name__,
supervisor_resource.__name__
]
```
可以看到代码都是在init_component中的，这个方法被contextmanager标记了，这样可以用with语句。__init__.py中的代码是import package的时候被首先执行的，init_component中的代码部分——那些from...import...和__all__被放在init_component的yield部分执行。
下面说下init_component部分：

   * scan_component:递归地把这个component的依赖列出来，更新component_dependencies，更新component_map
   * import这个component和子component的依赖
   * 如果component里面有init方法，执行

文章写作顺序有点乱，这部分加载其实是在执行veil.server.supervisor.up之前进行的。

...To Be Continue...