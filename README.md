# 便单日历组件 calendar

## 视频讲解
https://www.bilibili.com/video/BV1mC4y1e7t4/?vd_source=641f8b1723ed788de2111b3589facb43

## 约束限制
- 本示例仅支持标准系统上运行；
- 本示例支持API version 9版本SDK；
- 本示例需要使用DevEco Studio 3.1 Release版本进行编译运行；

## 安装教程
1. 代码克隆到本地，使用DevEco Studio打开编译

## 代码结构
```
-pages
  -elements
    -calendar.ets  //日历本体 
    -const.ets     //常量
    -day.ets       //日单元
    -month.ets     //月单元
    -tool.ets      //工具方法
    -week.ets      //周单元
```

## calendar关键代码解析
```
Swiper() {
  ForEach(this.data, (item: number[], index: number) => {
    month({
      showDate: item,
      offsetY: this.offsetY
    });
  })
}
.onChange((index) => {
  this.index = index;
  this.titleDate = this.data[this.index];
  this.refreshIndex()
})

-使用Swiper容器实现左右滑动切换月视图效果
-使用onChange监听swiper容器中显示的子组件的索引值
-索引值发生变化时调用refreshIndex()函数更新this.data数组,ForEach重新渲染月视图，实现无限左右滑动日历视图

refreshIndex() {
  this.changeIndex(this.index);
}
changeIndex(index: number) {
  if (this.showMonth) {
    this.data[(index + 2) % 3] = getNextNMonth(this.data[index], -1);
    this.data[(index + 1) % 3] = getNextNMonth(this.data[index], 1);
  } else {
    this.data[(index + 2) % 3] = getNextNDay(this.data[index], -7);
    this.data[(index + 1) % 3] = getNextNDay(this.data[index], 7);
  }
}
```

## tool工具函数介绍
```
/**
 * 获取n月后日期的值
 * @param date 组成某日的[年，月，日]值数组，[2024,2,1]
 * @param n
 * @returns 组成接下来n月后日期的[年，月，日]值数组
 */
getNextNMonth(date: number[], n: number): number[]

/**
 * 获取这个月日历显示的第一天日期的值
 * @param date 
 * @returns
 */
getStartDate(date: number[]): number[]

/**
 * 获取n天后日期的值
 * @param date 组成某日的[年，月，日]值数组
 * @param n
 * @returns 组成接下来n天后日期的[年，月，日]值数组
 */
getNextNDay(date: number[], n: number): number[]
```