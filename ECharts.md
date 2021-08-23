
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
