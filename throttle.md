## 节流防抖

在项目中我们经常会处理一些需要_节流防抖_的场景，比如：
- 滚动结束后可视区域的打点
- input输入框onchange事件
- 滑动分页等

## 函数实现
```js
/**
 * 节流函数
 * @param {function} func - 回调函数
 * @param {number} timeout - 等待时间
 */
export const throttle = (func, timeout) => {
    var timer; // 定时器
    return function() {
        const args = arguments;
        if (args[0] && args[0].persist) {
            args[0].persist();
        }

        timer && clearTimeout(timer);

        timer = setTimeout(() => {
            func.apply(func, args);
        }, timeout);
    };
};
```

页面
```js
class Home extends Component {
    constructor(props) {
        super(props);

        this.state = {
            number: 1,
        };

        this.onScroll = this.onScroll.bind(this);
        document.addEventListener('scroll', throttle(this.onScroll, 300));

        console.log(this);
    }

    onScroll() {
        console.log('scrollend...', document.documentElement.scrollTop);
    }

    handleChange(e) {
        console.log('handleChange...', e.target.value);
    }

    render() {
        return (
            <div className="home">
                <input onChange={throttle(this.handleChange, 500)} />
                <div>hello word</div>
            </div>
        );
    }
}
```

## 装饰器实现
```js
/**
 * 节流函数
 * @param {number} interval - 等待时间
 */
export function throttle(interval) {
    return function(target, key, descriptor) {
        var timer; // 定时器
        let fn = descriptor.value;
        const targetFn = target[key];

        descriptor.value = function() {
            const args = arguments;
            if (args[0] && args[0].persist) {
                args[0].persist();
            }
            timer && clearTimeout(timer);

            // 延迟执行
            timer = setTimeout(function() {
                fn.apply(targetFn, args);
            }, interval || 500);
        };

        return descriptor;
    };
}
```

页面
```js
class Home extends Component {
    constructor(props) {
        super(props);

        this.state = {
            number: 1,
        };

        document.addEventListener('scroll', this.onScroll);

        console.log(this);
    }

    @throttle(300)
    onScroll() {
        console.log('scrollend...', document.documentElement.scrollTop);
    }

    @throttle(500)
    handleChange(e) {
        console.log('handleChange...', e.target.value);
    }

    render() {
        return (
            <div className="home">
                <input onChange={this.handleChange} />
                <div>hello word</div>
            </div>
        );
    }
}
```