绘制多图脚本：  gnu.sh

set style data line 
set title noenhanced
set term svg size 1024,768

$data << EOD
0 8.158 8.158 0.000
1 8.750 8.750 0.000
2 9.167 9.167 0.000
3 9.078 9.078 0.000
4 66.708 66.708 0.000
5 149.966 149.966 0.000
6 149.958 149.958 0.000
7 150.007 150.007 0.000
8 150.007 150.007 0.000
9 150.007 150.007 0.000
10 150.007 150.007 0.000
11 150.007 150.007 0.000
12 150.007 150.007 0.000
13 150.007 150.007 0.000
14 150.007 150.007 0.000
15 150.007 150.007 0.000
16 150.007 150.007 0.000
17 150.007 150.007 0.000
18 150.007 150.007 0.000
19 150.007 150.007 0.000
20 150.007 150.007 0.000
EOD

set term push
set output '/proj/vmt_dev_4/shaojie/ML/graph_compare/0822_result_diff/Cluster1/other_features_comparison/area1__0__1__GPU0_Power_Socket_Power.svg'
set multiplot layout 4,1
set title "a.csv" 
plot $data u 1:2 notitle w l lc 'blue' lw 2
set title "b.csv"
plot $data u 1:3 notitle  w l lc 'green' lw 2
set title "Overlapping"
plot $data u 1:2  title "a.csv" noenhanced w l lc 'blue' lw 2, '' u 1:3 title "b.csv" noenhanced w l lc 'green' lw 2
set title "abs diff"
plot $data u 1:4  notitle w l lc 'orange' lw 2
unset multiplot
set term pop
