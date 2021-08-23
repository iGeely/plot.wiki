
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


axisLabel:{
         color:"#797979",
         fontSize:13,
         showMinLabel:false //不显示最小刻度线值
         showMaxLabel:false //不显示最大刻度线值
},

更多设置：
https://blog.csdn.net/qq_44774831/article/details/117767159