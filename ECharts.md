
1. 使用 dataset 简化数据管理
https://www.runoob.com/try/try.php?filename=tryecharts_dataset7
https://echarts.apache.org/examples/zh/editor.html?c=line-stack
dataset 的数据可以放在单独的 js 文件里，而后再导入。实现数据与行为分离。

2. 使用 zoomData 实现 zoom in/out 功能。
https://echarts.apache.org/examples/en/editor.html?c=doc-example/scatter-tutorial-dataZoom-1

3. Y 轴最小值通常是 0， 可能会浪费很多空白空间，可以设置 min：
    yAxis: {gridIndex: 0, 
                    min: function(value) {
                        return value.min * 0.6;   // 当前数据中最小值的 0.6
                    }
          },

更多 Y 轴设置方法：
min:0,  //取0为最小刻度
max: 100, //取100为最大刻度

min:'dataMin', //取最小值为最小刻度
max: 'dataMax', //取最大值为最大刻度

min: function(value) {//取最小值向下取整为最小刻度
    return Math.floor(value.min)
},
max: function(value) {//取最大值向上取整为最大刻度
    return  Math.ceil(value.max) 
},

scale: true, //自适应
minInterval: 0.1, //分割刻度

4.
axisLabel:{
         color:"#797979",
         fontSize:13,
         showMinLabel:false //不显示最小刻度线值
         showMaxLabel:false //不显示最大刻度线值
},