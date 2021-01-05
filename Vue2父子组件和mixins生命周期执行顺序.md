## 组件与mixins的执行顺序

```javascript
const m1 = {
  created () { console.log('m1 created') }
}
const m2 = {
  created () { console.log('m2 created') }
}
const app = new Vue({
  mixins: [m1, m2],
  created () { console.log('app created') }
})
```

**执行顺序:**

1. m1 created
2. m2 created
3. app created

每一个生命周期首先按照`mixins`队列里面的顺序执行相对应的生命周期. 最后才执行组件中的对应生命周期.
因为按照`vue`的设计思路, 不管如何最终以组件内部为准, 所以最后执行组件的相应方法逻辑, 避免被`mixins`覆盖

## 父子附件的生命周期执行顺序

```javascript
const c1 = {
  beforeCreate () { console.log('c1 beforeCreate') },
  created () { console.log('c1 created') },
  beforeMounte () { console.log('c1 beforeMounte') },
  mounted () { console.log('c1 mounted') },
  beforeUpdate () { console.log('c1 beforeUpdate') },
  updated () { console.log('c1 updated') },
  beforeDestroy () { console.log('c1 beforeDestroy') },
  destroyed () { console.log('c1 destroyed') }
}
const app = new Vue({
  components: { c1 },
  beforeCreate () { console.log('beforeCreate') },
  created () { console.log('created') },
  beforeMounte () { console.log('beforeMounte') },
  mounted () { console.log('mounted') },
  beforeUpdate () { console.log('beforeUpdate') },
  updated () { console.log('updated') },
  beforeDestroy () { console.log('beforeDestroy') },
  destroyed () { console.log('destroyed') }
})
```

**执行顺序:**

1. beforeCreate
2. created
3. c1 beforeCreate
4. c1 created
5. c1 beforeMounte
6. c1 mounted
7. mounted
8. beforeDestroy
9. c1 beforeDestroy
10. c1 destroyed
11. destroyed

子组件总是在父组件`created`创建之后实例化, 但是`mounted`比父组件早, 
档父组件进行`beforeDestroy`之后子组件会进行销毁操作, 一并执行`beforeDestroy`与`destroyed`

`beforeUpdate`,`updated`, 与`beforeDestroy`, `destroyed`类似
