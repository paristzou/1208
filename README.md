Word → R Markdown 練習文件
================

- [使用說明](#使用說明)
- [1. 研究目的](#1-研究目的)
- [2. 分析流程](#2-分析流程)
- [3. 示範資料](#3-示範資料)
- [4. R 程式碼](#4-r-程式碼)
- [5. 預期輸出](#5-預期輸出)

**練習目標：將 Word 的標題、粗體、編號、表格與 R 程式碼轉成可執行的
.Rmd**

## 使用說明

請先直接在這份 Word
文件中練習修改文字、粗體、編號與程式碼。完成後，將文件另存為
.docx，再交給 ChatGPT 協助轉換成 R Markdown。

## 1. 研究目的

本練習示範如何使用 R 語言進行簡單的基因表現資料整理與視覺化。

**主要目的**：比較 Control 與 Treatment
兩組樣本的基因表現量，並產生圖表與摘要表格。

## 2. 分析流程

1.  載入 R 套件與示範資料。
2.  檢查資料欄位與缺失值。
3.  計算每個基因在兩組中的平均表現量。
4.  繪製基因表現長條圖。
5.  輸出摘要表格。

## 3. 示範資料

下表為虛構的基因表現資料。每一列代表一個基因，每一組包含三個樣本。

| Gene      | Control_1 | Control_2 | Control_3 | Treat_1 | Treat_2 | Treat_3 |
|:----------|:---------:|:---------:|:---------:|:-------:|:-------:|:-------:|
| **TP53**  |    8.2    |    8.5    |    8.1    |   9.1   |   9.4   |   9.2   |
| **BRCA1** |    7.4    |    7.6    |    7.5    |   8.0   |   8.2   |   8.1   |
| **MKI67** |    5.1    |    5.3    |    5.2    |   7.2   |   7.5   |   7.4   |
| **ESR1**  |    9.0    |    8.8    |    9.1    |   6.8   |   6.9   |   6.7   |
| **EGFR**  |    4.5    |    4.7    |    4.6    |   6.0   |   6.2   |   6.1   |

## 4. R 程式碼

> **注意**：原始文件此區塊的程式碼實際為 R 基礎語法與 `gapminder`
> 資料集練習，尚未包含上述基因表現資料（TP53
> 等）的處理與繪圖程式。以下依原始文件分段整理為獨立的 R Code Chunks。

### 4.1 基礎運算與變數指派

``` r
print("Hello World")
```

    ## [1] "Hello World"

``` r
2 + 2
```

    ## [1] 4

``` r
2 - 2
```

    ## [1] 0

``` r
4 * 3
```

    ## [1] 12

``` r
10 / 2
```

    ## [1] 5

``` r
2 + 2 * 3
```

    ## [1] 8

``` r
2 + (2 * 3)
```

    ## [1] 8

``` r
(2 + 2) * 3
```

    ## [1] 12

``` r
pi
```

    ## [1] 3.141593

``` r
sin(pi/2)
```

    ## [1] 1

``` r
cos(pi)
```

    ## [1] -1

``` r
tan(2)
```

    ## [1] -2.18504

``` r
log(1)
```

    ## [1] 0

``` r
x <- 10
x <- 12
myNumber <- 25
x
```

    ## [1] 12

``` r
myNumber
```

    ## [1] 25

``` r
sqrt(myNumber)
```

    ## [1] 5

``` r
x + myNumber
```

    ## [1] 37

``` r
x <- 21
x
```

    ## [1] 21

``` r
x <- myNumber
x
```

    ## [1] 25

``` r
y <- x + myNumber; y
```

    ## [1] 50

``` r
myNumber <- myNumber + sqrt(16)
myNumber
```

    ## [1] 29

``` r
sin(x)
```

    ## [1] -0.1323518

### 4.2 數列、常態分布與說明文件查詢

``` r
seq(from = 3, to = 20, by = 4)
```

    ## [1]  3  7 11 15 19

``` r
haha <- seq(3, 20, 4)
```

``` r
# this will produce a random set of numbers, so everyone will get a different set of numbers
rnorm(n=100)
```

    ##   [1]  0.50018827 -0.89895687 -0.60951535  0.19839908 -1.01646308  0.21749448
    ##   [7] -0.76970793  0.05247210 -0.44526147 -0.68151218 -1.50677113 -0.02322476
    ##  [13]  0.31509956 -0.61713584  0.85700103  0.02412471  1.25091051 -0.14075865
    ##  [19] -1.06388823 -2.56162830  0.43681179 -0.95408261  0.41689900 -1.87091011
    ##  [25]  1.26312013 -0.16833081  1.37230323 -0.24216971  0.79438873 -0.15139906
    ##  [31] -0.06800894  1.17588707  0.25076607  1.30260545 -0.13413735  0.49755507
    ##  [37] -0.04457325 -1.01124111 -0.48120081  3.07226527 -0.38228352  0.09203654
    ##  [43]  1.13773413 -1.10486340  0.04004947  0.84882069 -1.00808835  0.75903814
    ##  [49]  0.62881183 -0.42402017 -0.91225067 -0.97052510  2.08830095  1.02538294
    ##  [55] -0.89896699 -2.20871221  0.60124759  0.59847700  0.87584442 -0.26394331
    ##  [61] -0.67580549 -0.79241992  1.51274707 -0.51133374 -1.90352138 -0.64203555
    ##  [67] -0.95033753 -0.70450558 -2.17991359  0.89328661  0.33507417 -0.77547854
    ##  [73] -2.48967187 -0.21085308  0.51454293 -2.35512362 -0.35298366 -0.59924542
    ##  [79]  0.17123223 -0.01822641 -0.88569092  1.21556910  0.90041205  1.20960866
    ##  [85] -0.10553944  2.15864439  0.55522691  0.28994121 -0.32523852 -0.41493430
    ##  [91] -0.07530974  1.41457198  0.44063031  0.02748085  0.41317744 -0.37000083
    ##  [97] -0.85387418 -0.29746487 -0.85482666 -2.17551652

``` r
?rnorm
```

``` r
?rnorm
```

``` r
rnorm(n=10, mean=2, sd=3)
```

    ##  [1]  4.226220  2.113462 -4.138772 -2.926477 -2.463978 -2.789480 -2.148725
    ##  [8]  1.179419  2.974878 -1.113471

``` r
rnorm(10, 2, 3)
```

    ##  [1] -0.8334466  4.6471819  1.1365004 -0.7642211  2.9351799  0.2989343
    ##  [7]  1.3866221 -1.1475777  6.1568039  4.0687426

### 4.3 向量建立、索引與資料型別

``` r
x <- c(3,4,5,6)
x
```

    ## [1] 3 4 5 6

``` r
class(x)
```

    ## [1] "numeric"

``` r
x <- 3:6
x
```

    ## [1] 3 4 5 6

``` r
x[1]
```

    ## [1] 3

``` r
x[4]
```

    ## [1] 6

``` r
x <- 1:10
y <- x*2
y
```

    ##  [1]  2  4  6  8 10 12 14 16 18 20

``` r
z <- x^2
z
```

    ##  [1]   1   4   9  16  25  36  49  64  81 100

``` r
x + y
```

    ##  [1]  3  6  9 12 15 18 21 24 27 30

``` r
hehe <- x + y
hehe
```

    ##  [1]  3  6  9 12 15 18 21 24 27 30

``` r
x <- c("A","B","C","D")
x
```

    ## [1] "A" "B" "C" "D"

``` r
## try and ignore the eval=FALSE on the line above...we'll explain what this means later
x <- c(A, B, C, D)
```

    ## Error in eval(expr, envir) : object 'A' not found

``` r
x <- c(TRUE,TRUE,FALSE)
```

``` r
x <- c("A","A", "B","B","C")
x == "A"
```

    ## [1]  TRUE  TRUE FALSE FALSE FALSE

``` r
x != "A"
```

    ## [1] FALSE FALSE  TRUE  TRUE  TRUE

``` r
x <- rnorm(10)
x > 0
```

    ##  [1]  TRUE FALSE FALSE  TRUE  TRUE  TRUE  TRUE FALSE  TRUE  TRUE

``` r
x <- c(1, 2, "three")
x
```

    ## [1] "1"     "2"     "three"

### 4.4 套件載入與外部檔案讀取 (`gapminder.csv`)

``` r
## RColorBrewer is a package for making nice colours
library(RColorBrewer)
```

``` r
#install.packages("RColorBrewer")
library(RColorBrewer)
```

``` r
getwd()
```

``` r
# 檢查工作目錄是否存在 gapminder.csv
file.exists("gapminder.csv")
```

    ## [1] TRUE

``` r
file.choose()
```

``` r
# 注意：若工作目錄缺少 gapminder.csv，此行及後續相關區塊將會報錯
gapminder <- read.csv("gapminder.csv")
class(gapminder)
```

    ## [1] "data.frame"

``` r
View(gapminder)
dim(gapminder)
```

``` r
test <- read.delim("gapminder.csv")
head(test)
```

    ##        country.continent.year.lifeExp.pop.gdpPercap
    ## 1  Afghanistan,Asia,1952,28.801,8425333,779.4453145
    ## 2  Afghanistan,Asia,1957,30.332,9240934,820.8530296
    ## 3   Afghanistan,Asia,1962,31.997,10267083,853.10071
    ## 4  Afghanistan,Asia,1967,34.02,11537966,836.1971382
    ## 5 Afghanistan,Asia,1972,36.088,13079460,739.9811058
    ## 6   Afghanistan,Asia,1977,38.438,14880372,786.11336

``` r
dim(test)
```

    ## [1] 1704    1

### 4.5 資料框檢視、篩選與排序

``` r
gapminder$country
```

    ## [1] "Bangladesh"

``` r
summary(gapminder)
```

    ##       country         continent         year         lifeExp     
    ##  Length   :1704   Length   :1704   Min.   :1952   Min.   :23.60  
    ##  N.unique : 142   N.unique :   5   1st Qu.:1966   1st Qu.:48.20  
    ##  N.blank  :   0   N.blank  :   0   Median :1980   Median :60.71  
    ##  Min.nchar:   4   Min.nchar:   4   Mean   :1980   Mean   :59.47  
    ##  Max.nchar:  24   Max.nchar:   8   3rd Qu.:1993   3rd Qu.:70.85  
    ##                                    Max.   :2007   Max.   :82.60  
    ##       pop              gdpPercap       
    ##  Min.   :6.001e+04   Min.   :   241.2  
    ##  1st Qu.:2.794e+06   1st Qu.:  1202.1  
    ##  Median :7.024e+06   Median :  3531.8  
    ##  Mean   :2.960e+07   Mean   :  7215.3  
    ##  3rd Qu.:1.959e+07   3rd Qu.:  9325.5  
    ##  Max.   :1.319e+09   Max.   :113523.1

``` r
gapminder[1,2]
gapminder[2,1]
gapminder[c(1,2,3),1]
gapminder[c(1,2,3),c(1,2,3)]
```

``` r
gapminder
```

``` r
gapminder[1,]
gapminder[,1]
```

``` r
gapminder[1:3,1:2]
gapminder[seq(1,1704,length.out = 10),1:4]
```

``` r
head(gapminder)
```

    ##       country continent year lifeExp      pop gdpPercap
    ## 1 Afghanistan      Asia 1952  28.801  8425333  779.4453
    ## 2 Afghanistan      Asia 1957  30.332  9240934  820.8530
    ## 3 Afghanistan      Asia 1962  31.997 10267083  853.1007
    ## 4 Afghanistan      Asia 1967  34.020 11537966  836.1971
    ## 5 Afghanistan      Asia 1972  36.088 13079460  739.9811
    ## 6 Afghanistan      Asia 1977  38.438 14880372  786.1134

``` r
gapminder[1:3]
```

``` r
gapminder$lifeExp < 40
```

``` r
gapminder[gapminder$lifeExp < 40, ]
```

``` r
gapminder[gapminder$lifeExp < 40, 1:4]
```

``` r
gapminder[gapminder$country == "Zambia",]
```

    ##      country continent year lifeExp      pop gdpPercap
    ## 1681  Zambia    Africa 1952  42.038  2672000  1147.389
    ## 1682  Zambia    Africa 1957  44.077  3016000  1311.957
    ## 1683  Zambia    Africa 1962  46.023  3421000  1452.726
    ## 1684  Zambia    Africa 1967  47.768  3900000  1777.077
    ## 1685  Zambia    Africa 1972  50.107  4506497  1773.498
    ## 1686  Zambia    Africa 1977  51.386  5216550  1588.688
    ## 1687  Zambia    Africa 1982  51.821  6100407  1408.679
    ## 1688  Zambia    Africa 1987  50.821  7272406  1213.315
    ## 1689  Zambia    Africa 1992  46.100  8381163  1210.885
    ## 1690  Zambia    Africa 1997  40.238  9417789  1071.354
    ## 1691  Zambia    Africa 2002  39.193 10595811  1071.614
    ## 1692  Zambia    Africa 2007  42.384 11746035  1271.212

``` r
gapminder[grep("land", gapminder$country),]
```

``` r
gapminder[gapminder$country == "Zambia" | gapminder$country == "Zimbabwe",]
gapminder[gapminder$country %in% c("Zambia","Zimbabwe"),]
```

    ##      country continent year lifeExp     pop gdpPercap
    ## 1681  Zambia    Africa 1952  42.038 2672000  1147.389
    ## 1682  Zambia    Africa 1957  44.077 3016000  1311.957
    ## 1683  Zambia    Africa 1962  46.023 3421000  1452.726
    ## 1684  Zambia    Africa 1967  47.768 3900000  1777.077
    ## 1685  Zambia    Africa 1972  50.107 4506497  1773.498
    ## 1686  Zambia    Africa 1977  51.386 5216550  1588.688

``` r
gapminder[gapminder$country == "Zambia" & gapminder$lifeExp < 40,]
```

    ##      country continent year lifeExp      pop gdpPercap
    ## 1691  Zambia    Africa 2002  39.193 10595811  1071.614

``` r
gapminder[gapminder$continent != "Europe",]
```

    ##                       country continent year  lifeExp        pop   gdpPercap
    ## 1                 Afghanistan      Asia 1952 28.80100    8425333    779.4453
    ## 2                 Afghanistan      Asia 1957 30.33200    9240934    820.8530
    ## 3                 Afghanistan      Asia 1962 31.99700   10267083    853.1007
    ## 4                 Afghanistan      Asia 1967 34.02000   11537966    836.1971
    ## 5                 Afghanistan      Asia 1972 36.08800   13079460    739.9811
    ## 6                 Afghanistan      Asia 1977 38.43800   14880372    786.1134
    ## 7                 Afghanistan      Asia 1982 39.85400   12881816    978.0114
    ## 8                 Afghanistan      Asia 1987 40.82200   13867957    852.3959
    ## 9                 Afghanistan      Asia 1992 41.67400   16317921    649.3414
    ## 10                Afghanistan      Asia 1997 41.76300   22227415    635.3414
    ## 11                Afghanistan      Asia 2002 42.12900   25268405    726.7341
    ## 12                Afghanistan      Asia 2007 43.82800   31889923    974.5803
    ## 25                    Algeria    Africa 1952 43.07700    9279525   2449.0082
    ## 26                    Algeria    Africa 1957 45.68500   10270856   3013.9760
    ## 27                    Algeria    Africa 1962 48.30300   11000948   2550.8169
    ## 28                    Algeria    Africa 1967 51.40700   12760499   3246.9918
    ## 29                    Algeria    Africa 1972 54.51800   14760787   4182.6638
    ## 30                    Algeria    Africa 1977 58.01400   17152804   4910.4168
    ## 31                    Algeria    Africa 1982 61.36800   20033753   5745.1602
    ## 32                    Algeria    Africa 1987 65.79900   23254956   5681.3585
    ## 33                    Algeria    Africa 1992 67.74400   26298373   5023.2166
    ## 34                    Algeria    Africa 1997 69.15200   29072015   4797.2951
    ## 35                    Algeria    Africa 2002 70.99400   31287142   5288.0404
    ## 36                    Algeria    Africa 2007 72.30100   33333216   6223.3675
    ## 37                     Angola    Africa 1952 30.01500    4232095   3520.6103
    ## 38                     Angola    Africa 1957 31.99900    4561361   3827.9405
    ## 39                     Angola    Africa 1962 34.00000    4826015   4269.2767
    ## 40                     Angola    Africa 1967 35.98500    5247469   5522.7764
    ## 41                     Angola    Africa 1972 37.92800    5894858   5473.2880
    ## 42                     Angola    Africa 1977 39.48300    6162675   3008.6474
    ## 43                     Angola    Africa 1982 39.94200    7016384   2756.9537
    ## 44                     Angola    Africa 1987 39.90600    7874230   2430.2083
    ## 45                     Angola    Africa 1992 40.64700    8735988   2627.8457
    ## 46                     Angola    Africa 1997 40.96300    9875024   2277.1409
    ## 47                     Angola    Africa 2002 41.00300   10866106   2773.2873
    ## 48                     Angola    Africa 2007 42.73100   12420476   4797.2313
    ## 49                  Argentina  Americas 1952 62.48500   17876956   5911.3151
    ## 50                  Argentina  Americas 1957 64.39900   19610538   6856.8562
    ## 51                  Argentina  Americas 1962 65.14200   21283783   7133.1660
    ## 52                  Argentina  Americas 1967 65.63400   22934225   8052.9530
    ## 53                  Argentina  Americas 1972 67.06500   24779799   9443.0385
    ## 54                  Argentina  Americas 1977 68.48100   26983828  10079.0267
    ## 55                  Argentina  Americas 1982 69.94200   29341374   8997.8974
    ## 56                  Argentina  Americas 1987 70.77400   31620918   9139.6714
    ## 57                  Argentina  Americas 1992 71.86800   33958947   9308.4187
    ## 58                  Argentina  Americas 1997 73.27500   36203463  10967.2820
    ## 59                  Argentina  Americas 2002 74.34000   38331121   8797.6407
    ## 60                  Argentina  Americas 2007 75.32000   40301927  12779.3796
    ## 61                  Australia   Oceania 1952 69.12000    8691212  10039.5956
    ## 62                  Australia   Oceania 1957 70.33000    9712569  10949.6496
    ## 63                  Australia   Oceania 1962 70.93000   10794968  12217.2269
    ## 64                  Australia   Oceania 1967 71.10000   11872264  14526.1246
    ## 65                  Australia   Oceania 1972 71.93000   13177000  16788.6295
    ## 66                  Australia   Oceania 1977 73.49000   14074100  18334.1975
    ## 67                  Australia   Oceania 1982 74.74000   15184200  19477.0093
    ## 68                  Australia   Oceania 1987 76.32000   16257249  21888.8890
    ## 69                  Australia   Oceania 1992 77.56000   17481977  23424.7668
    ## 70                  Australia   Oceania 1997 78.83000   18565243  26997.9366
    ## 71                  Australia   Oceania 2002 80.37000   19546792  30687.7547
    ## 72                  Australia   Oceania 2007 81.23500   20434176  34435.3674
    ## 85                    Bahrain      Asia 1952 50.93900     120447   9867.0848
    ## 86                    Bahrain      Asia 1957 53.83200     138655  11635.7995
    ## 87                    Bahrain      Asia 1962 56.92300     171863  12753.2751
    ## 88                    Bahrain      Asia 1967 59.92300     202182  14804.6727
    ## 89                    Bahrain      Asia 1972 63.30000     230800  18268.6584
    ## 90                    Bahrain      Asia 1977 65.59300     297410  19340.1020
    ## 91                    Bahrain      Asia 1982 69.05200     377967  19211.1473
    ## 92                    Bahrain      Asia 1987 70.75000     454612  18524.0241
    ## 93                    Bahrain      Asia 1992 72.60100     529491  19035.5792
    ## 94                    Bahrain      Asia 1997 73.92500     598561  20292.0168
    ## 95                    Bahrain      Asia 2002 74.79500     656397  23403.5593
    ## 96                    Bahrain      Asia 2007 75.63500     708573  29796.0483
    ## 97                 Bangladesh      Asia 1952 37.48400   46886859    684.2442
    ## 98                 Bangladesh      Asia 1957 39.34800   51365468    661.6375
    ## 99                 Bangladesh      Asia 1962 41.21600   56839289    686.3416
    ## 100                Bangladesh      Asia 1967 43.45300   62821884    721.1861
    ## 101                Bangladesh      Asia 1972 45.25200   70759295    630.2336
    ## 102                Bangladesh      Asia 1977 46.92300   80428306    659.8772
    ## 103                Bangladesh      Asia 1982 50.00900   93074406    676.9819
    ## 104                Bangladesh      Asia 1987 52.81900  103764241    751.9794
    ## 105                Bangladesh      Asia 1992 56.01800  113704579    837.8102
    ## 106                Bangladesh      Asia 1997 59.41200  123315288    972.7700
    ## 107                Bangladesh      Asia 2002 62.01300  135656790   1136.3904
    ## 108                Bangladesh      Asia 2007 64.06200  150448339   1391.2538
    ## 121                     Benin    Africa 1952 38.22300    1738315   1062.7522
    ## 122                     Benin    Africa 1957 40.35800    1925173    959.6011
    ## 123                     Benin    Africa 1962 42.61800    2151895    949.4991
    ## 124                     Benin    Africa 1967 44.88500    2427334   1035.8314
    ## 125                     Benin    Africa 1972 47.01400    2761407   1085.7969
    ## 126                     Benin    Africa 1977 49.19000    3168267   1029.1613
    ## 127                     Benin    Africa 1982 50.90400    3641603   1277.8976
    ## 128                     Benin    Africa 1987 52.33700    4243788   1225.8560
    ## 129                     Benin    Africa 1992 53.91900    4981671   1191.2077
    ## 130                     Benin    Africa 1997 54.77700    6066080   1232.9753
    ## 131                     Benin    Africa 2002 54.40600    7026113   1372.8779
    ## 132                     Benin    Africa 2007 56.72800    8078314   1441.2849
    ## 133                   Bolivia  Americas 1952 40.41400    2883315   2677.3263
    ## 134                   Bolivia  Americas 1957 41.89000    3211738   2127.6863
    ## 135                   Bolivia  Americas 1962 43.42800    3593918   2180.9725
    ## 136                   Bolivia  Americas 1967 45.03200    4040665   2586.8861
    ## 137                   Bolivia  Americas 1972 46.71400    4565872   2980.3313
    ## 138                   Bolivia  Americas 1977 50.02300    5079716   3548.0978
    ## 139                   Bolivia  Americas 1982 53.85900    5642224   3156.5105
    ## 140                   Bolivia  Americas 1987 57.25100    6156369   2753.6915
    ## 141                   Bolivia  Americas 1992 59.95700    6893451   2961.6997
    ## 142                   Bolivia  Americas 1997 62.05000    7693188   3326.1432
    ## 143                   Bolivia  Americas 2002 63.88300    8445134   3413.2627
    ## 144                   Bolivia  Americas 2007 65.55400    9119152   3822.1371
    ## 157                  Botswana    Africa 1952 47.62200     442308    851.2411
    ## 158                  Botswana    Africa 1957 49.61800     474639    918.2325
    ## 159                  Botswana    Africa 1962 51.52000     512764    983.6540
    ## 160                  Botswana    Africa 1967 53.29800     553541   1214.7093
    ## 161                  Botswana    Africa 1972 56.02400     619351   2263.6111
    ## 162                  Botswana    Africa 1977 59.31900     781472   3214.8578
    ## 163                  Botswana    Africa 1982 61.48400     970347   4551.1421
    ## 164                  Botswana    Africa 1987 63.62200    1151184   6205.8839
    ## 165                  Botswana    Africa 1992 62.74500    1342614   7954.1116
    ## 166                  Botswana    Africa 1997 52.55600    1536536   8647.1423
    ## 167                  Botswana    Africa 2002 46.63400    1630347  11003.6051
    ## 168                  Botswana    Africa 2007 50.72800    1639131  12569.8518
    ## 169                    Brazil  Americas 1952 50.91700   56602560   2108.9444
    ## 170                    Brazil  Americas 1957 53.28500   65551171   2487.3660
    ## 171                    Brazil  Americas 1962 55.66500   76039390   3336.5858
    ## 172                    Brazil  Americas 1967 57.63200   88049823   3429.8644
    ## 173                    Brazil  Americas 1972 59.50400  100840058   4985.7115
    ## 174                    Brazil  Americas 1977 61.48900  114313951   6660.1187
    ## 175                    Brazil  Americas 1982 63.33600  128962939   7030.8359
    ## 176                    Brazil  Americas 1987 65.20500  142938076   7807.0958
    ## 177                    Brazil  Americas 1992 67.05700  155975974   6950.2830
    ## 178                    Brazil  Americas 1997 69.38800  168546719   7957.9808
    ## 179                    Brazil  Americas 2002 71.00600  179914212   8131.2128
    ## 180                    Brazil  Americas 2007 72.39000  190010647   9065.8008
    ## 193              Burkina Faso    Africa 1952 31.97500    4469979    543.2552
    ## 194              Burkina Faso    Africa 1957 34.90600    4713416    617.1835
    ## 195              Burkina Faso    Africa 1962 37.81400    4919632    722.5120
    ## 196              Burkina Faso    Africa 1967 40.69700    5127935    794.8266
    ## 197              Burkina Faso    Africa 1972 43.59100    5433886    854.7360
    ## 198              Burkina Faso    Africa 1977 46.13700    5889574    743.3870
    ## 199              Burkina Faso    Africa 1982 48.12200    6634596    807.1986
    ## 200              Burkina Faso    Africa 1987 49.55700    7586551    912.0631
    ## 201              Burkina Faso    Africa 1992 50.26000    8878303    931.7528
    ## 202              Burkina Faso    Africa 1997 50.32400   10352843    946.2950
    ## 203              Burkina Faso    Africa 2002 50.65000   12251209   1037.6452
    ## 204              Burkina Faso    Africa 2007 52.29500   14326203   1217.0330
    ## 205                   Burundi    Africa 1952 39.03100    2445618    339.2965
    ## 206                   Burundi    Africa 1957 40.53300    2667518    379.5646
    ## 207                   Burundi    Africa 1962 42.04500    2961915    355.2032
    ## 208                   Burundi    Africa 1967 43.54800    3330989    412.9775
    ## 209                   Burundi    Africa 1972 44.05700    3529983    464.0995
    ## 210                   Burundi    Africa 1977 45.91000    3834415    556.1033
    ## 211                   Burundi    Africa 1982 47.47100    4580410    559.6032
    ## 212                   Burundi    Africa 1987 48.21100    5126023    621.8188
    ## 213                   Burundi    Africa 1992 44.73600    5809236    631.6999
    ## 214                   Burundi    Africa 1997 45.32600    6121610    463.1151
    ## 215                   Burundi    Africa 2002 47.36000    7021078    446.4035
    ## 216                   Burundi    Africa 2007 49.58000    8390505    430.0707
    ## 217                  Cambodia      Asia 1952 39.41700    4693836    368.4693
    ## 218                  Cambodia      Asia 1957 41.36600    5322536    434.0383
    ## 219                  Cambodia      Asia 1962 43.41500    6083619    496.9136
    ## 220                  Cambodia      Asia 1967 45.41500    6960067    523.4323
    ## 221                  Cambodia      Asia 1972 40.31700    7450606    421.6240
    ## 222                  Cambodia      Asia 1977 31.22000    6978607    524.9722
    ## 223                  Cambodia      Asia 1982 50.95700    7272485    624.4755
    ## 224                  Cambodia      Asia 1987 53.91400    8371791    683.8956
    ## 225                  Cambodia      Asia 1992 55.80300   10150094    682.3032
    ## 226                  Cambodia      Asia 1997 56.53400   11782962    734.2852
    ## 227                  Cambodia      Asia 2002 56.75200   12926707    896.2260
    ## 228                  Cambodia      Asia 2007 59.72300   14131858   1713.7787
    ## 229                  Cameroon    Africa 1952 38.52300    5009067   1172.6677
    ## 230                  Cameroon    Africa 1957 40.42800    5359923   1313.0481
    ## 231                  Cameroon    Africa 1962 42.64300    5793633   1399.6074
    ## 232                  Cameroon    Africa 1967 44.79900    6335506   1508.4531
    ## 233                  Cameroon    Africa 1972 47.04900    7021028   1684.1465
    ## 234                  Cameroon    Africa 1977 49.35500    7959865   1783.4329
    ## 235                  Cameroon    Africa 1982 52.96100    9250831   2367.9833
    ## 236                  Cameroon    Africa 1987 54.98500   10780667   2602.6642
    ## 237                  Cameroon    Africa 1992 54.31400   12467171   1793.1633
    ## 238                  Cameroon    Africa 1997 52.19900   14195809   1694.3375
    ## 239                  Cameroon    Africa 2002 49.85600   15929988   1934.0114
    ## 240                  Cameroon    Africa 2007 50.43000   17696293   2042.0952
    ## 241                    Canada  Americas 1952 68.75000   14785584  11367.1611
    ## 242                    Canada  Americas 1957 69.96000   17010154  12489.9501
    ## 243                    Canada  Americas 1962 71.30000   18985849  13462.4855
    ## 244                    Canada  Americas 1967 72.13000   20819767  16076.5880
    ## 245                    Canada  Americas 1972 72.88000   22284500  18970.5709
    ## 246                    Canada  Americas 1977 74.21000   23796400  22090.8831
    ## 247                    Canada  Americas 1982 75.76000   25201900  22898.7921
    ## 248                    Canada  Americas 1987 76.86000   26549700  26626.5150
    ## 249                    Canada  Americas 1992 77.95000   28523502  26342.8843
    ## 250                    Canada  Americas 1997 78.61000   30305843  28954.9259
    ## 251                    Canada  Americas 2002 79.77000   31902268  33328.9651
    ## 252                    Canada  Americas 2007 80.65300   33390141  36319.2350
    ## 253  Central African Republic    Africa 1952 35.46300    1291695   1071.3107
    ## 254  Central African Republic    Africa 1957 37.46400    1392284   1190.8443
    ## 255  Central African Republic    Africa 1962 39.47500    1523478   1193.0688
    ## 256  Central African Republic    Africa 1967 41.47800    1733638   1136.0566
    ## 257  Central African Republic    Africa 1972 43.45700    1927260   1070.0133
    ## 258  Central African Republic    Africa 1977 46.77500    2167533   1109.3743
    ## 259  Central African Republic    Africa 1982 48.29500    2476971    956.7530
    ## 260  Central African Republic    Africa 1987 50.48500    2840009    844.8764
    ## 261  Central African Republic    Africa 1992 49.39600    3265124    747.9055
    ## 262  Central African Republic    Africa 1997 46.06600    3696513    740.5063
    ## 263  Central African Republic    Africa 2002 43.30800    4048013    738.6906
    ## 264  Central African Republic    Africa 2007 44.74100    4369038    706.0165
    ## 265                      Chad    Africa 1952 38.09200    2682462   1178.6659
    ## 266                      Chad    Africa 1957 39.88100    2894855   1308.4956
    ## 267                      Chad    Africa 1962 41.71600    3150417   1389.8176
    ## 268                      Chad    Africa 1967 43.60100    3495967   1196.8106
    ## 269                      Chad    Africa 1972 45.56900    3899068   1104.1040
    ## 270                      Chad    Africa 1977 47.38300    4388260   1133.9850
    ## 271                      Chad    Africa 1982 49.51700    4875118    797.9081
    ## 272                      Chad    Africa 1987 51.05100    5498955    952.3861
    ## 273                      Chad    Africa 1992 51.72400    6429417   1058.0643
    ## 274                      Chad    Africa 1997 51.57300    7562011   1004.9614
    ## 275                      Chad    Africa 2002 50.52500    8835739   1156.1819
    ## 276                      Chad    Africa 2007 50.65100   10238807   1704.0637
    ## 277                     Chile  Americas 1952 54.74500    6377619   3939.9788
    ## 278                     Chile  Americas 1957 56.07400    7048426   4315.6227
    ## 279                     Chile  Americas 1962 57.92400    7961258   4519.0943
    ## 280                     Chile  Americas 1967 60.52300    8858908   5106.6543
    ## 281                     Chile  Americas 1972 63.44100    9717524   5494.0244
    ## 282                     Chile  Americas 1977 67.05200   10599793   4756.7638
    ## 283                     Chile  Americas 1982 70.56500   11487112   5095.6657
    ## 284                     Chile  Americas 1987 72.49200   12463354   5547.0638
    ## 285                     Chile  Americas 1992 74.12600   13572994   7596.1260
    ## 286                     Chile  Americas 1997 75.81600   14599929  10118.0532
    ## 287                     Chile  Americas 2002 77.86000   15497046  10778.7838
    ## 288                     Chile  Americas 2007 78.55300   16284741  13171.6388
    ## 289                     China      Asia 1952 44.00000  556263527    400.4486
    ## 290                     China      Asia 1957 50.54896  637408000    575.9870
    ## 291                     China      Asia 1962 44.50136  665770000    487.6740
    ## 292                     China      Asia 1967 58.38112  754550000    612.7057
    ## 293                     China      Asia 1972 63.11888  862030000    676.9001
    ## 294                     China      Asia 1977 63.96736  943455000    741.2375
    ## 295                     China      Asia 1982 65.52500 1000281000    962.4214
    ## 296                     China      Asia 1987 67.27400 1084035000   1378.9040
    ## 297                     China      Asia 1992 68.69000 1164970000   1655.7842
    ## 298                     China      Asia 1997 70.42600 1230075000   2289.2341
    ## 299                     China      Asia 2002 72.02800 1280400000   3119.2809
    ## 300                     China      Asia 2007 72.96100 1318683096   4959.1149
    ## 301                  Colombia  Americas 1952 50.64300   12350771   2144.1151
    ## 302                  Colombia  Americas 1957 55.11800   14485993   2323.8056
    ## 303                  Colombia  Americas 1962 57.86300   17009885   2492.3511
    ## 304                  Colombia  Americas 1967 59.96300   19764027   2678.7298
    ## 305                  Colombia  Americas 1972 61.62300   22542890   3264.6600
    ## 306                  Colombia  Americas 1977 63.83700   25094412   3815.8079
    ## 307                  Colombia  Americas 1982 66.65300   27764644   4397.5757
    ## 308                  Colombia  Americas 1987 67.76800   30964245   4903.2191
    ## 309                  Colombia  Americas 1992 68.42100   34202721   5444.6486
    ## 310                  Colombia  Americas 1997 70.31300   37657830   6117.3617
    ## 311                  Colombia  Americas 2002 71.68200   41008227   5755.2600
    ## 312                  Colombia  Americas 2007 72.88900   44227550   7006.5804
    ## 313                   Comoros    Africa 1952 40.71500     153936   1102.9909
    ## 314                   Comoros    Africa 1957 42.46000     170928   1211.1485
    ## 315                   Comoros    Africa 1962 44.46700     191689   1406.6483
    ## 316                   Comoros    Africa 1967 46.47200     217378   1876.0296
    ## 317                   Comoros    Africa 1972 48.94400     250027   1937.5777
    ## 318                   Comoros    Africa 1977 50.93900     304739   1172.6030
    ## 319                   Comoros    Africa 1982 52.93300     348643   1267.1001
    ## 320                   Comoros    Africa 1987 54.92600     395114   1315.9808
    ## 321                   Comoros    Africa 1992 57.93900     454429   1246.9074
    ## 322                   Comoros    Africa 1997 60.66000     527982   1173.6182
    ## 323                   Comoros    Africa 2002 62.97400     614382   1075.8116
    ## 324                   Comoros    Africa 2007 65.15200     710960    986.1479
    ## 325          Congo, Dem. Rep.    Africa 1952 39.14300   14100005    780.5423
    ## 326          Congo, Dem. Rep.    Africa 1957 40.65200   15577932    905.8602
    ## 327          Congo, Dem. Rep.    Africa 1962 42.12200   17486434    896.3146
    ## 328          Congo, Dem. Rep.    Africa 1967 44.05600   19941073    861.5932
    ## 329          Congo, Dem. Rep.    Africa 1972 45.98900   23007669    904.8961
    ## 330          Congo, Dem. Rep.    Africa 1977 47.80400   26480870    795.7573
    ## 331          Congo, Dem. Rep.    Africa 1982 47.78400   30646495    673.7478
    ## 332          Congo, Dem. Rep.    Africa 1987 47.41200   35481645    672.7748
    ## 333          Congo, Dem. Rep.    Africa 1992 45.54800   41672143    457.7192
    ## 334          Congo, Dem. Rep.    Africa 1997 42.58700   47798986    312.1884
    ## 335          Congo, Dem. Rep.    Africa 2002 44.96600   55379852    241.1659
    ## 336          Congo, Dem. Rep.    Africa 2007 46.46200   64606759    277.5519
    ## 337               Congo, Rep.    Africa 1952 42.11100     854885   2125.6214
    ## 338               Congo, Rep.    Africa 1957 45.05300     940458   2315.0566
    ## 339               Congo, Rep.    Africa 1962 48.43500    1047924   2464.7832
    ## 340               Congo, Rep.    Africa 1967 52.04000    1179760   2677.9396
    ## 341               Congo, Rep.    Africa 1972 54.90700    1340458   3213.1527
    ## 342               Congo, Rep.    Africa 1977 55.62500    1536769   3259.1790
    ## 343               Congo, Rep.    Africa 1982 56.69500    1774735   4879.5075
    ## 344               Congo, Rep.    Africa 1987 57.47000    2064095   4201.1949
    ## 345               Congo, Rep.    Africa 1992 56.43300    2409073   4016.2395
    ## 346               Congo, Rep.    Africa 1997 52.96200    2800947   3484.1644
    ## 347               Congo, Rep.    Africa 2002 52.97000    3328795   3484.0620
    ## 348               Congo, Rep.    Africa 2007 55.32200    3800610   3632.5578
    ## 349                Costa Rica  Americas 1952 57.20600     926317   2627.0095
    ## 350                Costa Rica  Americas 1957 60.02600    1112300   2990.0108
    ## 351                Costa Rica  Americas 1962 62.84200    1345187   3460.9370
    ## 352                Costa Rica  Americas 1967 65.42400    1588717   4161.7278
    ## 353                Costa Rica  Americas 1972 67.84900    1834796   5118.1469
    ## 354                Costa Rica  Americas 1977 70.75000    2108457   5926.8770
    ## 355                Costa Rica  Americas 1982 73.45000    2424367   5262.7348
    ## 356                Costa Rica  Americas 1987 74.75200    2799811   5629.9153
    ## 357                Costa Rica  Americas 1992 75.71300    3173216   6160.4163
    ## 358                Costa Rica  Americas 1997 77.26000    3518107   6677.0453
    ## 359                Costa Rica  Americas 2002 78.12300    3834934   7723.4472
    ## 360                Costa Rica  Americas 2007 78.78200    4133884   9645.0614
    ## 361             Cote d'Ivoire    Africa 1952 40.47700    2977019   1388.5947
    ## 362             Cote d'Ivoire    Africa 1957 42.46900    3300000   1500.8959
    ## 363             Cote d'Ivoire    Africa 1962 44.93000    3832408   1728.8694
    ## 364             Cote d'Ivoire    Africa 1967 47.35000    4744870   2052.0505
    ## 365             Cote d'Ivoire    Africa 1972 49.80100    6071696   2378.2011
    ## 366             Cote d'Ivoire    Africa 1977 52.37400    7459574   2517.7365
    ## 367             Cote d'Ivoire    Africa 1982 53.98300    9025951   2602.7102
    ## 368             Cote d'Ivoire    Africa 1987 54.65500   10761098   2156.9561
    ## 369             Cote d'Ivoire    Africa 1992 52.04400   12772596   1648.0738
    ## 370             Cote d'Ivoire    Africa 1997 47.99100   14625967   1786.2654
    ## 371             Cote d'Ivoire    Africa 2002 46.83200   16252726   1648.8008
    ## 372             Cote d'Ivoire    Africa 2007 48.32800   18013409   1544.7501
    ## 385                      Cuba  Americas 1952 59.42100    6007797   5586.5388
    ## 386                      Cuba  Americas 1957 62.32500    6640752   6092.1744
    ## 387                      Cuba  Americas 1962 65.24600    7254373   5180.7559
    ## 388                      Cuba  Americas 1967 68.29000    8139332   5690.2680
    ## 389                      Cuba  Americas 1972 70.72300    8831348   5305.4453
    ## 390                      Cuba  Americas 1977 72.64900    9537988   6380.4950
    ## 391                      Cuba  Americas 1982 73.71700    9789224   7316.9181
    ## 392                      Cuba  Americas 1987 74.17400   10239839   7532.9248
    ## 393                      Cuba  Americas 1992 74.41400   10723260   5592.8440
    ## 394                      Cuba  Americas 1997 76.15100   10983007   5431.9904
    ## 395                      Cuba  Americas 2002 77.15800   11226999   6340.6467
    ## 396                      Cuba  Americas 2007 78.27300   11416987   8948.1029
    ## 421                  Djibouti    Africa 1952 34.81200      63149   2669.5295
    ## 422                  Djibouti    Africa 1957 37.32800      71851   2864.9691
    ## 423                  Djibouti    Africa 1962 39.69300      89898   3020.9893
    ## 424                  Djibouti    Africa 1967 42.07400     127617   3020.0505
    ## 425                  Djibouti    Africa 1972 44.36600     178848   3694.2124
    ## 426                  Djibouti    Africa 1977 46.51900     228694   3081.7610
    ## 427                  Djibouti    Africa 1982 48.81200     305991   2879.4681
    ## 428                  Djibouti    Africa 1987 50.04000     311025   2880.1026
    ## 429                  Djibouti    Africa 1992 51.60400     384156   2377.1562
    ## 430                  Djibouti    Africa 1997 53.15700     417908   1895.0170
    ## 431                  Djibouti    Africa 2002 53.37300     447416   1908.2609
    ## 432                  Djibouti    Africa 2007 54.79100     496374   2082.4816
    ## 433        Dominican Republic  Americas 1952 45.92800    2491346   1397.7171
    ## 434        Dominican Republic  Americas 1957 49.82800    2923186   1544.4030
    ## 435        Dominican Republic  Americas 1962 53.45900    3453434   1662.1374
    ## 436        Dominican Republic  Americas 1967 56.75100    4049146   1653.7230
    ## 437        Dominican Republic  Americas 1972 59.63100    4671329   2189.8745
    ## 438        Dominican Republic  Americas 1977 61.78800    5302800   2681.9889
    ## 439        Dominican Republic  Americas 1982 63.72700    5968349   2861.0924
    ## 440        Dominican Republic  Americas 1987 66.04600    6655297   2899.8422
    ## 441        Dominican Republic  Americas 1992 68.45700    7351181   3044.2142
    ## 442        Dominican Republic  Americas 1997 69.95700    7992357   3614.1013
    ## 443        Dominican Republic  Americas 2002 70.84700    8650322   4563.8082
    ## 444        Dominican Republic  Americas 2007 72.23500    9319622   6025.3748
    ## 445                   Ecuador  Americas 1952 48.35700    3548753   3522.1107
    ## 446                   Ecuador  Americas 1957 51.35600    4058385   3780.5467
    ## 447                   Ecuador  Americas 1962 54.64000    4681707   4086.1141
    ## 448                   Ecuador  Americas 1967 56.67800    5432424   4579.0742
    ## 449                   Ecuador  Americas 1972 58.79600    6298651   5280.9947
    ## 450                   Ecuador  Americas 1977 61.31000    7278866   6679.6233
    ## 451                   Ecuador  Americas 1982 64.34200    8365850   7213.7913
    ## 452                   Ecuador  Americas 1987 67.23100    9545158   6481.7770
    ## 453                   Ecuador  Americas 1992 69.61300   10748394   7103.7026
    ## 454                   Ecuador  Americas 1997 72.31200   11911819   7429.4559
    ## 455                   Ecuador  Americas 2002 74.17300   12921234   5773.0445
    ## 456                   Ecuador  Americas 2007 74.99400   13755680   6873.2623
    ## 457                     Egypt    Africa 1952 41.89300   22223309   1418.8224
    ## 458                     Egypt    Africa 1957 44.44400   25009741   1458.9153
    ## 459                     Egypt    Africa 1962 46.99200   28173309   1693.3359
    ## 460                     Egypt    Africa 1967 49.29300   31681188   1814.8807
    ## 461                     Egypt    Africa 1972 51.13700   34807417   2024.0081
    ## 462                     Egypt    Africa 1977 53.31900   38783863   2785.4936
    ## 463                     Egypt    Africa 1982 56.00600   45681811   3503.7296
    ## 464                     Egypt    Africa 1987 59.79700   52799062   3885.4607
    ## 465                     Egypt    Africa 1992 63.67400   59402198   3794.7552
    ## 466                     Egypt    Africa 1997 67.21700   66134291   4173.1818
    ## 467                     Egypt    Africa 2002 69.80600   73312559   4754.6044
    ## 468                     Egypt    Africa 2007 71.33800   80264543   5581.1810
    ## 469               El Salvador  Americas 1952 45.26200    2042865   3048.3029
    ## 470               El Salvador  Americas 1957 48.57000    2355805   3421.5232
    ## 471               El Salvador  Americas 1962 52.30700    2747687   3776.8036
    ## 472               El Salvador  Americas 1967 55.85500    3232927   4358.5954
    ## 473               El Salvador  Americas 1972 58.20700    3790903   4520.2460
    ## 474               El Salvador  Americas 1977 56.69600    4282586   5138.9224
    ## 475               El Salvador  Americas 1982 56.60400    4474873   4098.3442
    ## 476               El Salvador  Americas 1987 63.15400    4842194   4140.4421
    ## 477               El Salvador  Americas 1992 66.79800    5274649   4444.2317
    ## 478               El Salvador  Americas 1997 69.53500    5783439   5154.8255
    ## 479               El Salvador  Americas 2002 70.73400    6353681   5351.5687
    ## 480               El Salvador  Americas 2007 71.87800    6939688   5728.3535
    ## 481         Equatorial Guinea    Africa 1952 34.48200     216964    375.6431
    ## 482         Equatorial Guinea    Africa 1957 35.98300     232922    426.0964
    ## 483         Equatorial Guinea    Africa 1962 37.48500     249220    582.8420
    ## 484         Equatorial Guinea    Africa 1967 38.98700     259864    915.5960
    ## 485         Equatorial Guinea    Africa 1972 40.51600     277603    672.4123
    ## 486         Equatorial Guinea    Africa 1977 42.02400     192675    958.5668
    ## 487         Equatorial Guinea    Africa 1982 43.66200     285483    927.8253
    ## 488         Equatorial Guinea    Africa 1987 45.66400     341244    966.8968
    ## 489         Equatorial Guinea    Africa 1992 47.54500     387838   1132.0550
    ## 490         Equatorial Guinea    Africa 1997 48.24500     439971   2814.4808
    ## 491         Equatorial Guinea    Africa 2002 49.34800     495627   7703.4959
    ## 492         Equatorial Guinea    Africa 2007 51.57900     551201  12154.0897
    ## 493                   Eritrea    Africa 1952 35.92800    1438760    328.9406
    ## 494                   Eritrea    Africa 1957 38.04700    1542611    344.1619
    ## 495                   Eritrea    Africa 1962 40.15800    1666618    380.9958
    ## 496                   Eritrea    Africa 1967 42.18900    1820319    468.7950
    ## 497                   Eritrea    Africa 1972 44.14200    2260187    514.3242
    ## 498                   Eritrea    Africa 1977 44.53500    2512642    505.7538
    ## 499                   Eritrea    Africa 1982 43.89000    2637297    524.8758
    ## 500                   Eritrea    Africa 1987 46.45300    2915959    521.1341
    ## 501                   Eritrea    Africa 1992 49.99100    3668440    582.8585
    ## 502                   Eritrea    Africa 1997 53.37800    4058319    913.4708
    ## 503                   Eritrea    Africa 2002 55.24000    4414865    765.3500
    ## 504                   Eritrea    Africa 2007 58.04000    4906585    641.3695
    ## 505                  Ethiopia    Africa 1952 34.07800   20860941    362.1463
    ## 506                  Ethiopia    Africa 1957 36.66700   22815614    378.9042
    ## 507                  Ethiopia    Africa 1962 40.05900   25145372    419.4564
    ## 508                  Ethiopia    Africa 1967 42.11500   27860297    516.1186
    ## 509                  Ethiopia    Africa 1972 43.51500   30770372    566.2439
    ## 510                  Ethiopia    Africa 1977 44.51000   34617799    556.8084
    ## 511                  Ethiopia    Africa 1982 44.91600   38111756    577.8607
    ## 512                  Ethiopia    Africa 1987 46.68400   42999530    573.7413
    ## 513                  Ethiopia    Africa 1992 48.09100   52088559    421.3535
    ## 514                  Ethiopia    Africa 1997 49.40200   59861301    515.8894
    ## 515                  Ethiopia    Africa 2002 50.72500   67946797    530.0535
    ## 516                  Ethiopia    Africa 2007 52.94700   76511887    690.8056
    ## 541                     Gabon    Africa 1952 37.00300     420702   4293.4765
    ## 542                     Gabon    Africa 1957 38.99900     434904   4976.1981
    ## 543                     Gabon    Africa 1962 40.48900     455661   6631.4592
    ## 544                     Gabon    Africa 1967 44.59800     489004   8358.7620
    ## 545                     Gabon    Africa 1972 48.69000     537977  11401.9484
    ## 546                     Gabon    Africa 1977 52.79000     706367  21745.5733
    ## 547                     Gabon    Africa 1982 56.56400     753874  15113.3619
    ## 548                     Gabon    Africa 1987 60.19000     880397  11864.4084
    ## 549                     Gabon    Africa 1992 61.36600     985739  13522.1575
    ## 550                     Gabon    Africa 1997 60.46100    1126189  14722.8419
    ## 551                     Gabon    Africa 2002 56.76100    1299304  12521.7139
    ## 552                     Gabon    Africa 2007 56.73500    1454867  13206.4845
    ## 553                    Gambia    Africa 1952 30.00000     284320    485.2307
    ## 554                    Gambia    Africa 1957 32.06500     323150    520.9267
    ## 555                    Gambia    Africa 1962 33.89600     374020    599.6503
    ## 556                    Gambia    Africa 1967 35.85700     439593    734.7829
    ## 557                    Gambia    Africa 1972 38.30800     517101    756.0868
    ## 558                    Gambia    Africa 1977 41.84200     608274    884.7553
    ## 559                    Gambia    Africa 1982 45.58000     715523    835.8096
    ## 560                    Gambia    Africa 1987 49.26500     848406    611.6589
    ## 561                    Gambia    Africa 1992 52.64400    1025384    665.6244
    ## 562                    Gambia    Africa 1997 55.86100    1235767    653.7302
    ## 563                    Gambia    Africa 2002 58.04100    1457766    660.5856
    ## 564                    Gambia    Africa 2007 59.44800    1688359    752.7497
    ## 577                     Ghana    Africa 1952 43.14900    5581001    911.2989
    ## 578                     Ghana    Africa 1957 44.77900    6391288   1043.5615
    ## 579                     Ghana    Africa 1962 46.45200    7355248   1190.0411
    ## 580                     Ghana    Africa 1967 48.07200    8490213   1125.6972
    ## 581                     Ghana    Africa 1972 49.87500    9354120   1178.2237
    ## 582                     Ghana    Africa 1977 51.75600   10538093    993.2240
    ## 583                     Ghana    Africa 1982 53.74400   11400338    876.0326
    ## 584                     Ghana    Africa 1987 55.72900   14168101    847.0061
    ## 585                     Ghana    Africa 1992 57.50100   16278738    925.0602
    ## 586                     Ghana    Africa 1997 58.55600   18418288   1005.2458
    ## 587                     Ghana    Africa 2002 58.45300   20550751   1111.9846
    ## 588                     Ghana    Africa 2007 60.02200   22873338   1327.6089
    ## 601                 Guatemala  Americas 1952 42.02300    3146381   2428.2378
    ## 602                 Guatemala  Americas 1957 44.14200    3640876   2617.1560
    ## 603                 Guatemala  Americas 1962 46.95400    4208858   2750.3644
    ## 604                 Guatemala  Americas 1967 50.01600    4690773   3242.5311
    ## 605                 Guatemala  Americas 1972 53.73800    5149581   4031.4083
    ## 606                 Guatemala  Americas 1977 56.02900    5703430   4879.9927
    ## 607                 Guatemala  Americas 1982 58.13700    6395630   4820.4948
    ## 608                 Guatemala  Americas 1987 60.78200    7326406   4246.4860
    ## 609                 Guatemala  Americas 1992 63.37300    8486949   4439.4508
    ## 610                 Guatemala  Americas 1997 66.32200    9803875   4684.3138
    ## 611                 Guatemala  Americas 2002 68.97800   11178650   4858.3475
    ## 612                 Guatemala  Americas 2007 70.25900   12572928   5186.0500
    ## 613                    Guinea    Africa 1952 33.60900    2664249    510.1965
    ## 614                    Guinea    Africa 1957 34.55800    2876726    576.2670
    ## 615                    Guinea    Africa 1962 35.75300    3140003    686.3737
    ## 616                    Guinea    Africa 1967 37.19700    3451418    708.7595
    ## 617                    Guinea    Africa 1972 38.84200    3811387    741.6662
    ## 618                    Guinea    Africa 1977 40.76200    4227026    874.6859
    ## 619                    Guinea    Africa 1982 42.89100    4710497    857.2504
    ## 620                    Guinea    Africa 1987 45.55200    5650262    805.5725
    ## 621                    Guinea    Africa 1992 48.57600    6990574    794.3484
    ## 622                    Guinea    Africa 1997 51.45500    8048834    869.4498
    ## 623                    Guinea    Africa 2002 53.67600    8807818    945.5836
    ## 624                    Guinea    Africa 2007 56.00700    9947814    942.6542
    ## 625             Guinea-Bissau    Africa 1952 32.50000     580653    299.8503
    ## 626             Guinea-Bissau    Africa 1957 33.48900     601095    431.7905
    ## 627             Guinea-Bissau    Africa 1962 34.48800     627820    522.0344
    ## 628             Guinea-Bissau    Africa 1967 35.49200     601287    715.5806
    ## 629             Guinea-Bissau    Africa 1972 36.48600     625361    820.2246
    ## 630             Guinea-Bissau    Africa 1977 37.46500     745228    764.7260
    ## 631             Guinea-Bissau    Africa 1982 39.32700     825987    838.1240
    ## 632             Guinea-Bissau    Africa 1987 41.24500     927524    736.4154
    ## 633             Guinea-Bissau    Africa 1992 43.26600    1050938    745.5399
    ## 634             Guinea-Bissau    Africa 1997 44.87300    1193708    796.6645
    ## 635             Guinea-Bissau    Africa 2002 45.50400    1332459    575.7047
    ## 636             Guinea-Bissau    Africa 2007 46.38800    1472041    579.2317
    ## 637                     Haiti  Americas 1952 37.57900    3201488   1840.3669
    ## 638                     Haiti  Americas 1957 40.69600    3507701   1726.8879
    ## 639                     Haiti  Americas 1962 43.59000    3880130   1796.5890
    ## 640                     Haiti  Americas 1967 46.24300    4318137   1452.0577
    ## 641                     Haiti  Americas 1972 48.04200    4698301   1654.4569
    ## 642                     Haiti  Americas 1977 49.92300    4908554   1874.2989
    ## 643                     Haiti  Americas 1982 51.46100    5198399   2011.1595
    ## 644                     Haiti  Americas 1987 53.63600    5756203   1823.0160
    ## 645                     Haiti  Americas 1992 55.08900    6326682   1456.3095
    ## 646                     Haiti  Americas 1997 56.67100    6913545   1341.7269
    ## 647                     Haiti  Americas 2002 58.13700    7607651   1270.3649
    ## 648                     Haiti  Americas 2007 60.91600    8502814   1201.6372
    ## 649                  Honduras  Americas 1952 41.91200    1517453   2194.9262
    ## 650                  Honduras  Americas 1957 44.66500    1770390   2220.4877
    ## 651                  Honduras  Americas 1962 48.04100    2090162   2291.1568
    ## 652                  Honduras  Americas 1967 50.92400    2500689   2538.2694
    ## 653                  Honduras  Americas 1972 53.88400    2965146   2529.8423
    ## 654                  Honduras  Americas 1977 57.40200    3055235   3203.2081
    ## 655                  Honduras  Americas 1982 60.90900    3669448   3121.7608
    ## 656                  Honduras  Americas 1987 64.49200    4372203   3023.0967
    ## 657                  Honduras  Americas 1992 66.39900    5077347   3081.6946
    ## 658                  Honduras  Americas 1997 67.65900    5867957   3160.4549
    ## 659                  Honduras  Americas 2002 68.56500    6677328   3099.7287
    ## 660                  Honduras  Americas 2007 70.19800    7483763   3548.3308
    ## 661          Hong Kong, China      Asia 1952 60.96000    2125900   3054.4212
    ## 662          Hong Kong, China      Asia 1957 64.75000    2736300   3629.0765
    ## 663          Hong Kong, China      Asia 1962 67.65000    3305200   4692.6483
    ## 664          Hong Kong, China      Asia 1967 70.00000    3722800   6197.9628
    ## 665          Hong Kong, China      Asia 1972 72.00000    4115700   8315.9281
    ## 666          Hong Kong, China      Asia 1977 73.60000    4583700  11186.1413
    ## 667          Hong Kong, China      Asia 1982 75.45000    5264500  14560.5305
    ## 668          Hong Kong, China      Asia 1987 76.20000    5584510  20038.4727
    ## 669          Hong Kong, China      Asia 1992 77.60100    5829696  24757.6030
    ## 670          Hong Kong, China      Asia 1997 80.00000    6495918  28377.6322
    ## 671          Hong Kong, China      Asia 2002 81.49500    6762476  30209.0152
    ## 672          Hong Kong, China      Asia 2007 82.20800    6980412  39724.9787
    ## 697                     India      Asia 1952 37.37300  372000000    546.5657
    ## 698                     India      Asia 1957 40.24900  409000000    590.0620
    ## 699                     India      Asia 1962 43.60500  454000000    658.3472
    ## 700                     India      Asia 1967 47.19300  506000000    700.7706
    ## 701                     India      Asia 1972 50.65100  567000000    724.0325
    ## 702                     India      Asia 1977 54.20800  634000000    813.3373
    ## 703                     India      Asia 1982 56.59600  708000000    855.7235
    ## 704                     India      Asia 1987 58.55300  788000000    976.5127
    ## 705                     India      Asia 1992 60.22300  872000000   1164.4068
    ## 706                     India      Asia 1997 61.76500  959000000   1458.8174
    ## 707                     India      Asia 2002 62.87900 1034172547   1746.7695
    ## 708                     India      Asia 2007 64.69800 1110396331   2452.2104
    ## 709                 Indonesia      Asia 1952 37.46800   82052000    749.6817
    ## 710                 Indonesia      Asia 1957 39.91800   90124000    858.9003
    ## 711                 Indonesia      Asia 1962 42.51800   99028000    849.2898
    ## 712                 Indonesia      Asia 1967 45.96400  109343000    762.4318
    ## 713                 Indonesia      Asia 1972 49.20300  121282000   1111.1079
    ## 714                 Indonesia      Asia 1977 52.70200  136725000   1382.7021
    ## 715                 Indonesia      Asia 1982 56.15900  153343000   1516.8730
    ## 716                 Indonesia      Asia 1987 60.13700  169276000   1748.3570
    ## 717                 Indonesia      Asia 1992 62.68100  184816000   2383.1409
    ## 718                 Indonesia      Asia 1997 66.04100  199278000   3119.3356
    ## 719                 Indonesia      Asia 2002 68.58800  211060000   2873.9129
    ## 720                 Indonesia      Asia 2007 70.65000  223547000   3540.6516
    ## 721                      Iran      Asia 1952 44.86900   17272000   3035.3260
    ## 722                      Iran      Asia 1957 47.18100   19792000   3290.2576
    ## 723                      Iran      Asia 1962 49.32500   22874000   4187.3298
    ## 724                      Iran      Asia 1967 52.46900   26538000   5906.7318
    ## 725                      Iran      Asia 1972 55.23400   30614000   9613.8186
    ## 726                      Iran      Asia 1977 57.70200   35480679  11888.5951
    ## 727                      Iran      Asia 1982 59.62000   43072751   7608.3346
    ## 728                      Iran      Asia 1987 63.04000   51889696   6642.8814
    ## 729                      Iran      Asia 1992 65.74200   60397973   7235.6532
    ## 730                      Iran      Asia 1997 68.04200   63327987   8263.5903
    ## 731                      Iran      Asia 2002 69.45100   66907826   9240.7620
    ## 732                      Iran      Asia 2007 70.96400   69453570  11605.7145
    ## 733                      Iraq      Asia 1952 45.32000    5441766   4129.7661
    ## 734                      Iraq      Asia 1957 48.43700    6248643   6229.3336
    ## 735                      Iraq      Asia 1962 51.45700    7240260   8341.7378
    ## 736                      Iraq      Asia 1967 54.45900    8519282   8931.4598
    ## 737                      Iraq      Asia 1972 56.95000   10061506   9576.0376
    ## 738                      Iraq      Asia 1977 60.41300   11882916  14688.2351
    ## 739                      Iraq      Asia 1982 62.03800   14173318  14517.9071
    ## 740                      Iraq      Asia 1987 65.04400   16543189  11643.5727
    ## 741                      Iraq      Asia 1992 59.46100   17861905   3745.6407
    ## 742                      Iraq      Asia 1997 58.81100   20775703   3076.2398
    ## 743                      Iraq      Asia 2002 57.04600   24001816   4390.7173
    ## 744                      Iraq      Asia 2007 59.54500   27499638   4471.0619
    ## 757                    Israel      Asia 1952 65.39000    1620914   4086.5221
    ## 758                    Israel      Asia 1957 67.84000    1944401   5385.2785
    ## 759                    Israel      Asia 1962 69.39000    2310904   7105.6307
    ## 760                    Israel      Asia 1967 70.75000    2693585   8393.7414
    ## 761                    Israel      Asia 1972 71.63000    3095893  12786.9322
    ## 762                    Israel      Asia 1977 73.06000    3495918  13306.6192
    ## 763                    Israel      Asia 1982 74.45000    3858421  15367.0292
    ## 764                    Israel      Asia 1987 75.60000    4203148  17122.4799
    ## 765                    Israel      Asia 1992 76.93000    4936550  18051.5225
    ## 766                    Israel      Asia 1997 78.26900    5531387  20896.6092
    ## 767                    Israel      Asia 2002 79.69600    6029529  21905.5951
    ## 768                    Israel      Asia 2007 80.74500    6426679  25523.2771
    ## 781                   Jamaica  Americas 1952 58.53000    1426095   2898.5309
    ## 782                   Jamaica  Americas 1957 62.61000    1535090   4756.5258
    ## 783                   Jamaica  Americas 1962 65.61000    1665128   5246.1075
    ## 784                   Jamaica  Americas 1967 67.51000    1861096   6124.7035
    ## 785                   Jamaica  Americas 1972 69.00000    1997616   7433.8893
    ## 786                   Jamaica  Americas 1977 70.11000    2156814   6650.1956
    ## 787                   Jamaica  Americas 1982 71.21000    2298309   6068.0513
    ## 788                   Jamaica  Americas 1987 71.77000    2326606   6351.2375
    ## 789                   Jamaica  Americas 1992 71.76600    2378618   7404.9237
    ## 790                   Jamaica  Americas 1997 72.26200    2531311   7121.9247
    ## 791                   Jamaica  Americas 2002 72.04700    2664659   6994.7749
    ## 792                   Jamaica  Americas 2007 72.56700    2780132   7320.8803
    ## 793                     Japan      Asia 1952 63.03000   86459025   3216.9563
    ## 794                     Japan      Asia 1957 65.50000   91563009   4317.6944
    ## 795                     Japan      Asia 1962 68.73000   95831757   6576.6495
    ## 796                     Japan      Asia 1967 71.43000  100825279   9847.7886
    ## 797                     Japan      Asia 1972 73.42000  107188273  14778.7864
    ## 798                     Japan      Asia 1977 75.38000  113872473  16610.3770
    ## 799                     Japan      Asia 1982 77.11000  118454974  19384.1057
    ## 800                     Japan      Asia 1987 78.67000  122091325  22375.9419
    ## 801                     Japan      Asia 1992 79.36000  124329269  26824.8951
    ## 802                     Japan      Asia 1997 80.69000  125956499  28816.5850
    ## 803                     Japan      Asia 2002 82.00000  127065841  28604.5919
    ## 804                     Japan      Asia 2007 82.60300  127467972  31656.0681
    ## 805                    Jordan      Asia 1952 43.15800     607914   1546.9078
    ## 806                    Jordan      Asia 1957 45.66900     746559   1886.0806
    ## 807                    Jordan      Asia 1962 48.12600     933559   2348.0092
    ## 808                    Jordan      Asia 1967 51.62900    1255058   2741.7963
    ## 809                    Jordan      Asia 1972 56.52800    1613551   2110.8563
    ## 810                    Jordan      Asia 1977 61.13400    1937652   2852.3516
    ## 811                    Jordan      Asia 1982 63.73900    2347031   4161.4160
    ## 812                    Jordan      Asia 1987 65.86900    2820042   4448.6799
    ## 813                    Jordan      Asia 1992 68.01500    3867409   3431.5936
    ## 814                    Jordan      Asia 1997 69.77200    4526235   3645.3796
    ## 815                    Jordan      Asia 2002 71.26300    5307470   3844.9172
    ## 816                    Jordan      Asia 2007 72.53500    6053193   4519.4612
    ## 817                     Kenya    Africa 1952 42.27000    6464046    853.5409
    ## 818                     Kenya    Africa 1957 44.68600    7454779    944.4383
    ## 819                     Kenya    Africa 1962 47.94900    8678557    896.9664
    ## 820                     Kenya    Africa 1967 50.65400   10191512   1056.7365
    ## 821                     Kenya    Africa 1972 53.55900   12044785   1222.3600
    ## 822                     Kenya    Africa 1977 56.15500   14500404   1267.6132
    ## 823                     Kenya    Africa 1982 58.76600   17661452   1348.2258
    ## 824                     Kenya    Africa 1987 59.33900   21198082   1361.9369
    ## 825                     Kenya    Africa 1992 59.28500   25020539   1341.9217
    ## 826                     Kenya    Africa 1997 54.40700   28263827   1360.4850
    ## 827                     Kenya    Africa 2002 50.99200   31386842   1287.5147
    ## 828                     Kenya    Africa 2007 54.11000   35610177   1463.2493
    ## 829          Korea, Dem. Rep.      Asia 1952 50.05600    8865488   1088.2778
    ## 830          Korea, Dem. Rep.      Asia 1957 54.08100    9411381   1571.1347
    ## 831          Korea, Dem. Rep.      Asia 1962 56.65600   10917494   1621.6936
    ## 832          Korea, Dem. Rep.      Asia 1967 59.94200   12617009   2143.5406
    ## 833          Korea, Dem. Rep.      Asia 1972 63.98300   14781241   3701.6215
    ## 834          Korea, Dem. Rep.      Asia 1977 67.15900   16325320   4106.3012
    ## 835          Korea, Dem. Rep.      Asia 1982 69.10000   17647518   4106.5253
    ## 836          Korea, Dem. Rep.      Asia 1987 70.64700   19067554   4106.4923
    ## 837          Korea, Dem. Rep.      Asia 1992 69.97800   20711375   3726.0635
    ## 838          Korea, Dem. Rep.      Asia 1997 67.72700   21585105   1690.7568
    ## 839          Korea, Dem. Rep.      Asia 2002 66.66200   22215365   1646.7582
    ## 840          Korea, Dem. Rep.      Asia 2007 67.29700   23301725   1593.0655
    ## 841               Korea, Rep.      Asia 1952 47.45300   20947571   1030.5922
    ## 842               Korea, Rep.      Asia 1957 52.68100   22611552   1487.5935
    ## 843               Korea, Rep.      Asia 1962 55.29200   26420307   1536.3444
    ## 844               Korea, Rep.      Asia 1967 57.71600   30131000   2029.2281
    ## 845               Korea, Rep.      Asia 1972 62.61200   33505000   3030.8767
    ## 846               Korea, Rep.      Asia 1977 64.76600   36436000   4657.2210
    ## 847               Korea, Rep.      Asia 1982 67.12300   39326000   5622.9425
    ## 848               Korea, Rep.      Asia 1987 69.81000   41622000   8533.0888
    ## 849               Korea, Rep.      Asia 1992 72.24400   43805450  12104.2787
    ## 850               Korea, Rep.      Asia 1997 74.64700   46173816  15993.5280
    ## 851               Korea, Rep.      Asia 2002 77.04500   47969150  19233.9882
    ## 852               Korea, Rep.      Asia 2007 78.62300   49044790  23348.1397
    ## 853                    Kuwait      Asia 1952 55.56500     160000 108382.3529
    ## 854                    Kuwait      Asia 1957 58.03300     212846 113523.1329
    ## 855                    Kuwait      Asia 1962 60.47000     358266  95458.1118
    ## 856                    Kuwait      Asia 1967 64.62400     575003  80894.8833
    ## 857                    Kuwait      Asia 1972 67.71200     841934 109347.8670
    ## 858                    Kuwait      Asia 1977 69.34300    1140357  59265.4771
    ## 859                    Kuwait      Asia 1982 71.30900    1497494  31354.0357
    ## 860                    Kuwait      Asia 1987 74.17400    1891487  28118.4300
    ## 861                    Kuwait      Asia 1992 75.19000    1418095  34932.9196
    ## 862                    Kuwait      Asia 1997 76.15600    1765345  40300.6200
    ## 863                    Kuwait      Asia 2002 76.90400    2111561  35110.1057
    ## 864                    Kuwait      Asia 2007 77.58800    2505559  47306.9898
    ## 865                   Lebanon      Asia 1952 55.92800    1439529   4834.8041
    ## 866                   Lebanon      Asia 1957 59.48900    1647412   6089.7869
    ## 867                   Lebanon      Asia 1962 62.09400    1886848   5714.5606
    ## 868                   Lebanon      Asia 1967 63.87000    2186894   6006.9830
    ## 869                   Lebanon      Asia 1972 65.42100    2680018   7486.3843
    ## 870                   Lebanon      Asia 1977 66.09900    3115787   8659.6968
    ## 871                   Lebanon      Asia 1982 66.98300    3086876   7640.5195
    ## 872                   Lebanon      Asia 1987 67.92600    3089353   5377.0913
    ## 873                   Lebanon      Asia 1992 69.29200    3219994   6890.8069
    ## 874                   Lebanon      Asia 1997 70.26500    3430388   8754.9639
    ## 875                   Lebanon      Asia 2002 71.02800    3677780   9313.9388
    ## 876                   Lebanon      Asia 2007 71.99300    3921278  10461.0587
    ## 877                   Lesotho    Africa 1952 42.13800     748747    298.8462
    ## 878                   Lesotho    Africa 1957 45.04700     813338    335.9971
    ## 879                   Lesotho    Africa 1962 47.74700     893143    411.8006
    ## 880                   Lesotho    Africa 1967 48.49200     996380    498.6390
    ## 881                   Lesotho    Africa 1972 49.76700    1116779    496.5816
    ## 882                   Lesotho    Africa 1977 52.20800    1251524    745.3695
    ## 883                   Lesotho    Africa 1982 55.07800    1411807    797.2631
    ## 884                   Lesotho    Africa 1987 57.18000    1599200    773.9932
    ## 885                   Lesotho    Africa 1992 59.68500    1803195    977.4863
    ## 886                   Lesotho    Africa 1997 55.55800    1982823   1186.1480
    ## 887                   Lesotho    Africa 2002 44.59300    2046772   1275.1846
    ## 888                   Lesotho    Africa 2007 42.59200    2012649   1569.3314
    ## 889                   Liberia    Africa 1952 38.48000     863308    575.5730
    ## 890                   Liberia    Africa 1957 39.48600     975950    620.9700
    ## 891                   Liberia    Africa 1962 40.50200    1112796    634.1952
    ## 892                   Liberia    Africa 1967 41.53600    1279406    713.6036
    ## 893                   Liberia    Africa 1972 42.61400    1482628    803.0055
    ## 894                   Liberia    Africa 1977 43.76400    1703617    640.3224
    ## 895                   Liberia    Africa 1982 44.85200    1956875    572.1996
    ## 896                   Liberia    Africa 1987 46.02700    2269414    506.1139
    ## 897                   Liberia    Africa 1992 40.80200    1912974    636.6229
    ## 898                   Liberia    Africa 1997 42.22100    2200725    609.1740
    ## 899                   Liberia    Africa 2002 43.75300    2814651    531.4824
    ## 900                   Liberia    Africa 2007 45.67800    3193942    414.5073
    ## 901                     Libya    Africa 1952 42.72300    1019729   2387.5481
    ## 902                     Libya    Africa 1957 45.28900    1201578   3448.2844
    ## 903                     Libya    Africa 1962 47.80800    1441863   6757.0308
    ## 904                     Libya    Africa 1967 50.22700    1759224  18772.7517
    ## 905                     Libya    Africa 1972 52.77300    2183877  21011.4972
    ## 906                     Libya    Africa 1977 57.44200    2721783  21951.2118
    ## 907                     Libya    Africa 1982 62.15500    3344074  17364.2754
    ## 908                     Libya    Africa 1987 66.23400    3799845  11770.5898
    ## 909                     Libya    Africa 1992 68.75500    4364501   9640.1385
    ## 910                     Libya    Africa 1997 71.55500    4759670   9467.4461
    ## 911                     Libya    Africa 2002 72.73700    5368585   9534.6775
    ## 912                     Libya    Africa 2007 73.95200    6036914  12057.4993
    ## 913                Madagascar    Africa 1952 36.68100    4762912   1443.0117
    ## 914                Madagascar    Africa 1957 38.86500    5181679   1589.2027
    ## 915                Madagascar    Africa 1962 40.84800    5703324   1643.3871
    ## 916                Madagascar    Africa 1967 42.88100    6334556   1634.0473
    ## 917                Madagascar    Africa 1972 44.85100    7082430   1748.5630
    ## 918                Madagascar    Africa 1977 46.88100    8007166   1544.2286
    ## 919                Madagascar    Africa 1982 48.96900    9171477   1302.8787
    ## 920                Madagascar    Africa 1987 49.35000   10568642   1155.4419
    ## 921                Madagascar    Africa 1992 52.21400   12210395   1040.6762
    ## 922                Madagascar    Africa 1997 54.97800   14165114    986.2959
    ## 923                Madagascar    Africa 2002 57.28600   16473477    894.6371
    ## 924                Madagascar    Africa 2007 59.44300   19167654   1044.7701
    ## 925                    Malawi    Africa 1952 36.25600    2917802    369.1651
    ## 926                    Malawi    Africa 1957 37.20700    3221238    416.3698
    ## 927                    Malawi    Africa 1962 38.41000    3628608    427.9011
    ## 928                    Malawi    Africa 1967 39.48700    4147252    495.5148
    ## 929                    Malawi    Africa 1972 41.76600    4730997    584.6220
    ## 930                    Malawi    Africa 1977 43.76700    5637246    663.2237
    ## 931                    Malawi    Africa 1982 45.64200    6502825    632.8039
    ## 932                    Malawi    Africa 1987 47.45700    7824747    635.5174
    ## 933                    Malawi    Africa 1992 49.42000   10014249    563.2000
    ## 934                    Malawi    Africa 1997 47.49500   10419991    692.2758
    ## 935                    Malawi    Africa 2002 45.00900   11824495    665.4231
    ## 936                    Malawi    Africa 2007 48.30300   13327079    759.3499
    ## 937                  Malaysia      Asia 1952 48.46300    6748378   1831.1329
    ## 938                  Malaysia      Asia 1957 52.10200    7739235   1810.0670
    ## 939                  Malaysia      Asia 1962 55.73700    8906385   2036.8849
    ## 940                  Malaysia      Asia 1967 59.37100   10154878   2277.7424
    ## 941                  Malaysia      Asia 1972 63.01000   11441462   2849.0948
    ## 942                  Malaysia      Asia 1977 65.25600   12845381   3827.9216
    ## 943                  Malaysia      Asia 1982 68.00000   14441916   4920.3560
    ## 944                  Malaysia      Asia 1987 69.50000   16331785   5249.8027
    ## 945                  Malaysia      Asia 1992 70.69300   18319502   7277.9128
    ## 946                  Malaysia      Asia 1997 71.93800   20476091  10132.9096
    ## 947                  Malaysia      Asia 2002 73.04400   22662365  10206.9779
    ## 948                  Malaysia      Asia 2007 74.24100   24821286  12451.6558
    ## 949                      Mali    Africa 1952 33.68500    3838168    452.3370
    ## 950                      Mali    Africa 1957 35.30700    4241884    490.3822
    ## 951                      Mali    Africa 1962 36.93600    4690372    496.1743
    ## 952                      Mali    Africa 1967 38.48700    5212416    545.0099
    ## 953                      Mali    Africa 1972 39.97700    5828158    581.3689
    ## 954                      Mali    Africa 1977 41.71400    6491649    686.3953
    ## 955                      Mali    Africa 1982 43.91600    6998256    618.0141
    ## 956                      Mali    Africa 1987 46.36400    7634008    684.1716
    ## 957                      Mali    Africa 1992 48.38800    8416215    739.0144
    ## 958                      Mali    Africa 1997 49.90300    9384984    790.2580
    ## 959                      Mali    Africa 2002 51.81800   10580176    951.4098
    ## 960                      Mali    Africa 2007 54.46700   12031795   1042.5816
    ## 961                Mauritania    Africa 1952 40.54300    1022556    743.1159
    ## 962                Mauritania    Africa 1957 42.33800    1076852    846.1203
    ## 963                Mauritania    Africa 1962 44.24800    1146757   1055.8960
    ## 964                Mauritania    Africa 1967 46.28900    1230542   1421.1452
    ## 965                Mauritania    Africa 1972 48.43700    1332786   1586.8518
    ## 966                Mauritania    Africa 1977 50.85200    1456688   1497.4922
    ## 967                Mauritania    Africa 1982 53.59900    1622136   1481.1502
    ## 968                Mauritania    Africa 1987 56.14500    1841240   1421.6036
    ## 969                Mauritania    Africa 1992 58.33300    2119465   1361.3698
    ## 970                Mauritania    Africa 1997 60.43000    2444741   1483.1361
    ## 971                Mauritania    Africa 2002 62.24700    2828858   1579.0195
    ## 972                Mauritania    Africa 2007 64.16400    3270065   1803.1515
    ## 973                 Mauritius    Africa 1952 50.98600     516556   1967.9557
    ## 974                 Mauritius    Africa 1957 58.08900     609816   2034.0380
    ## 975                 Mauritius    Africa 1962 60.24600     701016   2529.0675
    ## 976                 Mauritius    Africa 1967 61.55700     789309   2475.3876
    ## 977                 Mauritius    Africa 1972 62.94400     851334   2575.4842
    ## 978                 Mauritius    Africa 1977 64.93000     913025   3710.9830
    ## 979                 Mauritius    Africa 1982 66.71100     992040   3688.0377
    ## 980                 Mauritius    Africa 1987 68.74000    1042663   4783.5869
    ## 981                 Mauritius    Africa 1992 69.74500    1096202   6058.2538
    ## 982                 Mauritius    Africa 1997 70.73600    1149818   7425.7053
    ## 983                 Mauritius    Africa 2002 71.95400    1200206   9021.8159
    ## 984                 Mauritius    Africa 2007 72.80100    1250882  10956.9911
    ## 985                    Mexico  Americas 1952 50.78900   30144317   3478.1255
    ## 986                    Mexico  Americas 1957 55.19000   35015548   4131.5466
    ## 987                    Mexico  Americas 1962 58.29900   41121485   4581.6094
    ## 988                    Mexico  Americas 1967 60.11000   47995559   5754.7339
    ## 989                    Mexico  Americas 1972 62.36100   55984294   6809.4067
    ## 990                    Mexico  Americas 1977 65.03200   63759976   7674.9291
    ## 991                    Mexico  Americas 1982 67.40500   71640904   9611.1475
    ## 992                    Mexico  Americas 1987 69.49800   80122492   8688.1560
    ## 993                    Mexico  Americas 1992 71.45500   88111030   9472.3843
    ## 994                    Mexico  Americas 1997 73.67000   95895146   9767.2975
    ## 995                    Mexico  Americas 2002 74.90200  102479927  10742.4405
    ## 996                    Mexico  Americas 2007 76.19500  108700891  11977.5750
    ## 997                  Mongolia      Asia 1952 42.24400     800663    786.5669
    ## 998                  Mongolia      Asia 1957 45.24800     882134    912.6626
    ## 999                  Mongolia      Asia 1962 48.25100    1010280   1056.3540
    ## 1000                 Mongolia      Asia 1967 51.25300    1149500   1226.0411
    ## 1001                 Mongolia      Asia 1972 53.75400    1320500   1421.7420
    ## 1002                 Mongolia      Asia 1977 55.49100    1528000   1647.5117
    ## 1003                 Mongolia      Asia 1982 57.48900    1756032   2000.6031
    ## 1004                 Mongolia      Asia 1987 60.22200    2015133   2338.0083
    ## 1005                 Mongolia      Asia 1992 61.27100    2312802   1785.4020
    ## 1006                 Mongolia      Asia 1997 63.62500    2494803   1902.2521
    ## 1007                 Mongolia      Asia 2002 65.03300    2674234   2140.7393
    ## 1008                 Mongolia      Asia 2007 66.80300    2874127   3095.7723
    ## 1021                  Morocco    Africa 1952 42.87300    9939217   1688.2036
    ## 1022                  Morocco    Africa 1957 45.42300   11406350   1642.0023
    ## 1023                  Morocco    Africa 1962 47.92400   13056604   1566.3535
    ## 1024                  Morocco    Africa 1967 50.33500   14770296   1711.0448
    ## 1025                  Morocco    Africa 1972 52.86200   16660670   1930.1950
    ## 1026                  Morocco    Africa 1977 55.73000   18396941   2370.6200
    ## 1027                  Morocco    Africa 1982 59.65000   20198730   2702.6204
    ## 1028                  Morocco    Africa 1987 62.67700   22987397   2755.0470
    ## 1029                  Morocco    Africa 1992 65.39300   25798239   2948.0473
    ## 1030                  Morocco    Africa 1997 67.66000   28529501   2982.1019
    ## 1031                  Morocco    Africa 2002 69.61500   31167783   3258.4956
    ## 1032                  Morocco    Africa 2007 71.16400   33757175   3820.1752
    ## 1033               Mozambique    Africa 1952 31.28600    6446316    468.5260
    ## 1034               Mozambique    Africa 1957 33.77900    7038035    495.5868
    ## 1035               Mozambique    Africa 1962 36.16100    7788944    556.6864
    ## 1036               Mozambique    Africa 1967 38.11300    8680909    566.6692
    ## 1037               Mozambique    Africa 1972 40.32800    9809596    724.9178
    ## 1038               Mozambique    Africa 1977 42.49500   11127868    502.3197
    ## 1039               Mozambique    Africa 1982 42.79500   12587223    462.2114
    ## 1040               Mozambique    Africa 1987 42.86100   12891952    389.8762
    ## 1041               Mozambique    Africa 1992 44.28400   13160731    410.8968
    ## 1042               Mozambique    Africa 1997 46.34400   16603334    472.3461
    ## 1043               Mozambique    Africa 2002 44.02600   18473780    633.6179
    ## 1044               Mozambique    Africa 2007 42.08200   19951656    823.6856
    ## 1045                  Myanmar      Asia 1952 36.31900   20092996    331.0000
    ## 1046                  Myanmar      Asia 1957 41.90500   21731844    350.0000
    ## 1047                  Myanmar      Asia 1962 45.10800   23634436    388.0000
    ## 1048                  Myanmar      Asia 1967 49.37900   25870271    349.0000
    ## 1049                  Myanmar      Asia 1972 53.07000   28466390    357.0000
    ## 1050                  Myanmar      Asia 1977 56.05900   31528087    371.0000
    ## 1051                  Myanmar      Asia 1982 58.05600   34680442    424.0000
    ## 1052                  Myanmar      Asia 1987 58.33900   38028578    385.0000
    ## 1053                  Myanmar      Asia 1992 59.32000   40546538    347.0000
    ## 1054                  Myanmar      Asia 1997 60.32800   43247867    415.0000
    ## 1055                  Myanmar      Asia 2002 59.90800   45598081    611.0000
    ## 1056                  Myanmar      Asia 2007 62.06900   47761980    944.0000
    ## 1057                  Namibia    Africa 1952 41.72500     485831   2423.7804
    ## 1058                  Namibia    Africa 1957 45.22600     548080   2621.4481
    ## 1059                  Namibia    Africa 1962 48.38600     621392   3173.2156
    ## 1060                  Namibia    Africa 1967 51.15900     706640   3793.6948
    ## 1061                  Namibia    Africa 1972 53.86700     821782   3746.0809
    ## 1062                  Namibia    Africa 1977 56.43700     977026   3876.4860
    ## 1063                  Namibia    Africa 1982 58.96800    1099010   4191.1005
    ## 1064                  Namibia    Africa 1987 60.83500    1278184   3693.7313
    ## 1065                  Namibia    Africa 1992 61.99900    1554253   3804.5380
    ## 1066                  Namibia    Africa 1997 58.90900    1774766   3899.5243
    ## 1067                  Namibia    Africa 2002 51.47900    1972153   4072.3248
    ## 1068                  Namibia    Africa 2007 52.90600    2055080   4811.0604
    ## 1069                    Nepal      Asia 1952 36.15700    9182536    545.8657
    ## 1070                    Nepal      Asia 1957 37.68600    9682338    597.9364
    ## 1071                    Nepal      Asia 1962 39.39300   10332057    652.3969
    ## 1072                    Nepal      Asia 1967 41.47200   11261690    676.4422
    ## 1073                    Nepal      Asia 1972 43.97100   12412593    674.7881
    ## 1074                    Nepal      Asia 1977 46.74800   13933198    694.1124
    ## 1075                    Nepal      Asia 1982 49.59400   15796314    718.3731
    ## 1076                    Nepal      Asia 1987 52.53700   17917180    775.6325
    ## 1077                    Nepal      Asia 1992 55.72700   20326209    897.7404
    ## 1078                    Nepal      Asia 1997 59.42600   23001113   1010.8921
    ## 1079                    Nepal      Asia 2002 61.34000   25873917   1057.2063
    ## 1080                    Nepal      Asia 2007 63.78500   28901790   1091.3598
    ## 1093              New Zealand   Oceania 1952 69.39000    1994794  10556.5757
    ## 1094              New Zealand   Oceania 1957 70.26000    2229407  12247.3953
    ## 1095              New Zealand   Oceania 1962 71.24000    2488550  13175.6780
    ## 1096              New Zealand   Oceania 1967 71.52000    2728150  14463.9189
    ## 1097              New Zealand   Oceania 1972 71.89000    2929100  16046.0373
    ## 1098              New Zealand   Oceania 1977 72.22000    3164900  16233.7177
    ## 1099              New Zealand   Oceania 1982 73.84000    3210650  17632.4104
    ## 1100              New Zealand   Oceania 1987 74.32000    3317166  19007.1913
    ## 1101              New Zealand   Oceania 1992 76.33000    3437674  18363.3249
    ## 1102              New Zealand   Oceania 1997 77.55000    3676187  21050.4138
    ## 1103              New Zealand   Oceania 2002 79.11000    3908037  23189.8014
    ## 1104              New Zealand   Oceania 2007 80.20400    4115771  25185.0091
    ## 1105                Nicaragua  Americas 1952 42.31400    1165790   3112.3639
    ## 1106                Nicaragua  Americas 1957 45.43200    1358828   3457.4159
    ## 1107                Nicaragua  Americas 1962 48.63200    1590597   3634.3644
    ## 1108                Nicaragua  Americas 1967 51.88400    1865490   4643.3935
    ## 1109                Nicaragua  Americas 1972 55.15100    2182908   4688.5933
    ## 1110                Nicaragua  Americas 1977 57.47000    2554598   5486.3711
    ## 1111                Nicaragua  Americas 1982 59.29800    2979423   3470.3382
    ## 1112                Nicaragua  Americas 1987 62.00800    3344353   2955.9844
    ## 1113                Nicaragua  Americas 1992 65.84300    4017939   2170.1517
    ## 1114                Nicaragua  Americas 1997 68.42600    4609572   2253.0230
    ## 1115                Nicaragua  Americas 2002 70.83600    5146848   2474.5488
    ## 1116                Nicaragua  Americas 2007 72.89900    5675356   2749.3210
    ## 1117                    Niger    Africa 1952 37.44400    3379468    761.8794
    ## 1118                    Niger    Africa 1957 38.59800    3692184    835.5234
    ## 1119                    Niger    Africa 1962 39.48700    4076008    997.7661
    ## 1120                    Niger    Africa 1967 40.11800    4534062   1054.3849
    ## 1121                    Niger    Africa 1972 40.54600    5060262    954.2092
    ## 1122                    Niger    Africa 1977 41.29100    5682086    808.8971
    ## 1123                    Niger    Africa 1982 42.59800    6437188    909.7221
    ## 1124                    Niger    Africa 1987 44.55500    7332638    668.3000
    ## 1125                    Niger    Africa 1992 47.39100    8392818    581.1827
    ## 1126                    Niger    Africa 1997 51.31300    9666252    580.3052
    ## 1127                    Niger    Africa 2002 54.49600   11140655    601.0745
    ## 1128                    Niger    Africa 2007 56.86700   12894865    619.6769
    ## 1129                  Nigeria    Africa 1952 36.32400   33119096   1077.2819
    ## 1130                  Nigeria    Africa 1957 37.80200   37173340   1100.5926
    ## 1131                  Nigeria    Africa 1962 39.36000   41871351   1150.9275
    ## 1132                  Nigeria    Africa 1967 41.04000   47287752   1014.5141
    ## 1133                  Nigeria    Africa 1972 42.82100   53740085   1698.3888
    ## 1134                  Nigeria    Africa 1977 44.51400   62209173   1981.9518
    ## 1135                  Nigeria    Africa 1982 45.82600   73039376   1576.9738
    ## 1136                  Nigeria    Africa 1987 46.88600   81551520   1385.0296
    ## 1137                  Nigeria    Africa 1992 47.47200   93364244   1619.8482
    ## 1138                  Nigeria    Africa 1997 47.46400  106207839   1624.9413
    ## 1139                  Nigeria    Africa 2002 46.60800  119901274   1615.2864
    ## 1140                  Nigeria    Africa 2007 46.85900  135031164   2013.9773
    ## 1153                     Oman      Asia 1952 37.57800     507833   1828.2303
    ## 1154                     Oman      Asia 1957 40.08000     561977   2242.7466
    ## 1155                     Oman      Asia 1962 43.16500     628164   2924.6381
    ## 1156                     Oman      Asia 1967 46.98800     714775   4720.9427
    ## 1157                     Oman      Asia 1972 52.14300     829050  10618.0385
    ## 1158                     Oman      Asia 1977 57.36700    1004533  11848.3439
    ## 1159                     Oman      Asia 1982 62.72800    1301048  12954.7910
    ## 1160                     Oman      Asia 1987 67.73400    1593882  18115.2231
    ## 1161                     Oman      Asia 1992 71.19700    1915208  18616.7069
    ## 1162                     Oman      Asia 1997 72.49900    2283635  19702.0558
    ## 1163                     Oman      Asia 2002 74.19300    2713462  19774.8369
    ## 1164                     Oman      Asia 2007 75.64000    3204897  22316.1929
    ## 1165                 Pakistan      Asia 1952 43.43600   41346560    684.5971
    ## 1166                 Pakistan      Asia 1957 45.55700   46679944    747.0835
    ## 1167                 Pakistan      Asia 1962 47.67000   53100671    803.3427
    ## 1168                 Pakistan      Asia 1967 49.80000   60641899    942.4083
    ## 1169                 Pakistan      Asia 1972 51.92900   69325921   1049.9390
    ## 1170                 Pakistan      Asia 1977 54.04300   78152686   1175.9212
    ## 1171                 Pakistan      Asia 1982 56.15800   91462088   1443.4298
    ## 1172                 Pakistan      Asia 1987 58.24500  105186881   1704.6866
    ## 1173                 Pakistan      Asia 1992 60.83800  120065004   1971.8295
    ## 1174                 Pakistan      Asia 1997 61.81800  135564834   2049.3505
    ## 1175                 Pakistan      Asia 2002 63.61000  153403524   2092.7124
    ## 1176                 Pakistan      Asia 2007 65.48300  169270617   2605.9476
    ## 1177                   Panama  Americas 1952 55.19100     940080   2480.3803
    ## 1178                   Panama  Americas 1957 59.20100    1063506   2961.8009
    ## 1179                   Panama  Americas 1962 61.81700    1215725   3536.5403
    ## 1180                   Panama  Americas 1967 64.07100    1405486   4421.0091
    ## 1181                   Panama  Americas 1972 66.21600    1616384   5364.2497
    ## 1182                   Panama  Americas 1977 68.68100    1839782   5351.9121
    ## 1183                   Panama  Americas 1982 70.47200    2036305   7009.6016
    ## 1184                   Panama  Americas 1987 71.52300    2253639   7034.7792
    ## 1185                   Panama  Americas 1992 72.46200    2484997   6618.7431
    ## 1186                   Panama  Americas 1997 73.73800    2734531   7113.6923
    ## 1187                   Panama  Americas 2002 74.71200    2990875   7356.0319
    ## 1188                   Panama  Americas 2007 75.53700    3242173   9809.1856
    ## 1189                 Paraguay  Americas 1952 62.64900    1555876   1952.3087
    ## 1190                 Paraguay  Americas 1957 63.19600    1770902   2046.1547
    ## 1191                 Paraguay  Americas 1962 64.36100    2009813   2148.0271
    ## 1192                 Paraguay  Americas 1967 64.95100    2287985   2299.3763
    ## 1193                 Paraguay  Americas 1972 65.81500    2614104   2523.3380
    ## 1194                 Paraguay  Americas 1977 66.35300    2984494   3248.3733
    ## 1195                 Paraguay  Americas 1982 66.87400    3366439   4258.5036
    ## 1196                 Paraguay  Americas 1987 67.37800    3886512   3998.8757
    ## 1197                 Paraguay  Americas 1992 68.22500    4483945   4196.4111
    ## 1198                 Paraguay  Americas 1997 69.40000    5154123   4247.4003
    ## 1199                 Paraguay  Americas 2002 70.75500    5884491   3783.6742
    ## 1200                 Paraguay  Americas 2007 71.75200    6667147   4172.8385
    ## 1201                     Peru  Americas 1952 43.90200    8025700   3758.5234
    ## 1202                     Peru  Americas 1957 46.26300    9146100   4245.2567
    ## 1203                     Peru  Americas 1962 49.09600   10516500   4957.0380
    ## 1204                     Peru  Americas 1967 51.44500   12132200   5788.0933
    ## 1205                     Peru  Americas 1972 55.44800   13954700   5937.8273
    ## 1206                     Peru  Americas 1977 58.44700   15990099   6281.2909
    ## 1207                     Peru  Americas 1982 61.40600   18125129   6434.5018
    ## 1208                     Peru  Americas 1987 64.13400   20195924   6360.9434
    ## 1209                     Peru  Americas 1992 66.45800   22430449   4446.3809
    ## 1210                     Peru  Americas 1997 68.38600   24748122   5838.3477
    ## 1211                     Peru  Americas 2002 69.90600   26769436   5909.0201
    ## 1212                     Peru  Americas 2007 71.42100   28674757   7408.9056
    ## 1213              Philippines      Asia 1952 47.75200   22438691   1272.8810
    ## 1214              Philippines      Asia 1957 51.33400   26072194   1547.9448
    ## 1215              Philippines      Asia 1962 54.75700   30325264   1649.5522
    ## 1216              Philippines      Asia 1967 56.39300   35356600   1814.1274
    ## 1217              Philippines      Asia 1972 58.06500   40850141   1989.3741
    ## 1218              Philippines      Asia 1977 60.06000   46850962   2373.2043
    ## 1219              Philippines      Asia 1982 62.08200   53456774   2603.2738
    ## 1220              Philippines      Asia 1987 64.15100   60017788   2189.6350
    ## 1221              Philippines      Asia 1992 66.45800   67185766   2279.3240
    ## 1222              Philippines      Asia 1997 68.56400   75012988   2536.5349
    ## 1223              Philippines      Asia 2002 70.30300   82995088   2650.9211
    ## 1224              Philippines      Asia 2007 71.68800   91077287   3190.4810
    ## 1249              Puerto Rico  Americas 1952 64.28000    2227000   3081.9598
    ## 1250              Puerto Rico  Americas 1957 68.54000    2260000   3907.1562
    ## 1251              Puerto Rico  Americas 1962 69.62000    2448046   5108.3446
    ## 1252              Puerto Rico  Americas 1967 71.10000    2648961   6929.2777
    ## 1253              Puerto Rico  Americas 1972 72.16000    2847132   9123.0417
    ## 1254              Puerto Rico  Americas 1977 73.44000    3080828   9770.5249
    ## 1255              Puerto Rico  Americas 1982 73.75000    3279001  10330.9891
    ## 1256              Puerto Rico  Americas 1987 74.63000    3444468  12281.3419
    ## 1257              Puerto Rico  Americas 1992 73.91100    3585176  14641.5871
    ## 1258              Puerto Rico  Americas 1997 74.91700    3759430  16999.4333
    ## 1259              Puerto Rico  Americas 2002 77.77800    3859606  18855.6062
    ## 1260              Puerto Rico  Americas 2007 78.74600    3942491  19328.7090
    ## 1261                  Reunion    Africa 1952 52.72400     257700   2718.8853
    ## 1262                  Reunion    Africa 1957 55.09000     308700   2769.4518
    ## 1263                  Reunion    Africa 1962 57.66600     358900   3173.7233
    ## 1264                  Reunion    Africa 1967 60.54200     414024   4021.1757
    ## 1265                  Reunion    Africa 1972 64.27400     461633   5047.6586
    ## 1266                  Reunion    Africa 1977 67.06400     492095   4319.8041
    ## 1267                  Reunion    Africa 1982 69.88500     517810   5267.2194
    ## 1268                  Reunion    Africa 1987 71.91300     562035   5303.3775
    ## 1269                  Reunion    Africa 1992 73.61500     622191   6101.2558
    ## 1270                  Reunion    Africa 1997 74.77200     684810   6071.9414
    ## 1271                  Reunion    Africa 2002 75.74400     743981   6316.1652
    ## 1272                  Reunion    Africa 2007 76.44200     798094   7670.1226
    ## 1285                   Rwanda    Africa 1952 40.00000    2534927    493.3239
    ## 1286                   Rwanda    Africa 1957 41.50000    2822082    540.2894
    ## 1287                   Rwanda    Africa 1962 43.00000    3051242    597.4731
    ## 1288                   Rwanda    Africa 1967 44.10000    3451079    510.9637
    ## 1289                   Rwanda    Africa 1972 44.60000    3992121    590.5807
    ## 1290                   Rwanda    Africa 1977 45.00000    4657072    670.0806
    ## 1291                   Rwanda    Africa 1982 46.21800    5507565    881.5706
    ## 1292                   Rwanda    Africa 1987 44.02000    6349365    847.9912
    ## 1293                   Rwanda    Africa 1992 23.59900    7290203    737.0686
    ## 1294                   Rwanda    Africa 1997 36.08700    7212583    589.9445
    ## 1295                   Rwanda    Africa 2002 43.41300    7852401    785.6538
    ## 1296                   Rwanda    Africa 2007 46.24200    8860588    863.0885
    ## 1297    Sao Tome and Principe    Africa 1952 46.47100      60011    879.5836
    ## 1298    Sao Tome and Principe    Africa 1957 48.94500      61325    860.7369
    ## 1299    Sao Tome and Principe    Africa 1962 51.89300      65345   1071.5511
    ## 1300    Sao Tome and Principe    Africa 1967 54.42500      70787   1384.8406
    ## 1301    Sao Tome and Principe    Africa 1972 56.48000      76595   1532.9853
    ## 1302    Sao Tome and Principe    Africa 1977 58.55000      86796   1737.5617
    ## 1303    Sao Tome and Principe    Africa 1982 60.35100      98593   1890.2181
    ## 1304    Sao Tome and Principe    Africa 1987 61.72800     110812   1516.5255
    ## 1305    Sao Tome and Principe    Africa 1992 62.74200     125911   1428.7778
    ## 1306    Sao Tome and Principe    Africa 1997 63.30600     145608   1339.0760
    ## 1307    Sao Tome and Principe    Africa 2002 64.33700     170372   1353.0924
    ## 1308    Sao Tome and Principe    Africa 2007 65.52800     199579   1598.4351
    ## 1309             Saudi Arabia      Asia 1952 39.87500    4005677   6459.5548
    ## 1310             Saudi Arabia      Asia 1957 42.86800    4419650   8157.5912
    ## 1311             Saudi Arabia      Asia 1962 45.91400    4943029  11626.4197
    ## 1312             Saudi Arabia      Asia 1967 49.90100    5618198  16903.0489
    ## 1313             Saudi Arabia      Asia 1972 53.88600    6472756  24837.4287
    ## 1314             Saudi Arabia      Asia 1977 58.69000    8128505  34167.7626
    ## 1315             Saudi Arabia      Asia 1982 63.01200   11254672  33693.1753
    ## 1316             Saudi Arabia      Asia 1987 66.29500   14619745  21198.2614
    ## 1317             Saudi Arabia      Asia 1992 68.76800   16945857  24841.6178
    ## 1318             Saudi Arabia      Asia 1997 70.53300   21229759  20586.6902
    ## 1319             Saudi Arabia      Asia 2002 71.62600   24501530  19014.5412
    ## 1320             Saudi Arabia      Asia 2007 72.77700   27601038  21654.8319
    ## 1321                  Senegal    Africa 1952 37.27800    2755589   1450.3570
    ## 1322                  Senegal    Africa 1957 39.32900    3054547   1567.6530
    ## 1323                  Senegal    Africa 1962 41.45400    3430243   1654.9887
    ## 1324                  Senegal    Africa 1967 43.56300    3965841   1612.4046
    ## 1325                  Senegal    Africa 1972 45.81500    4588696   1597.7121
    ## 1326                  Senegal    Africa 1977 48.87900    5260855   1561.7691
    ## 1327                  Senegal    Africa 1982 52.37900    6147783   1518.4800
    ## 1328                  Senegal    Africa 1987 55.76900    7171347   1441.7207
    ## 1329                  Senegal    Africa 1992 58.19600    8307920   1367.8994
    ## 1330                  Senegal    Africa 1997 60.18700    9535314   1392.3683
    ## 1331                  Senegal    Africa 2002 61.60000   10870037   1519.6353
    ## 1332                  Senegal    Africa 2007 63.06200   12267493   1712.4721
    ## 1345             Sierra Leone    Africa 1952 30.33100    2143249    879.7877
    ## 1346             Sierra Leone    Africa 1957 31.57000    2295678   1004.4844
    ## 1347             Sierra Leone    Africa 1962 32.76700    2467895   1116.6399
    ## 1348             Sierra Leone    Africa 1967 34.11300    2662190   1206.0435
    ## 1349             Sierra Leone    Africa 1972 35.40000    2879013   1353.7598
    ## 1350             Sierra Leone    Africa 1977 36.78800    3140897   1348.2852
    ## 1351             Sierra Leone    Africa 1982 38.44500    3464522   1465.0108
    ## 1352             Sierra Leone    Africa 1987 40.00600    3868905   1294.4478
    ## 1353             Sierra Leone    Africa 1992 38.33300    4260884   1068.6963
    ## 1354             Sierra Leone    Africa 1997 39.89700    4578212    574.6482
    ## 1355             Sierra Leone    Africa 2002 41.01200    5359092    699.4897
    ## 1356             Sierra Leone    Africa 2007 42.56800    6144562    862.5408
    ## 1357                Singapore      Asia 1952 60.39600    1127000   2315.1382
    ## 1358                Singapore      Asia 1957 63.17900    1445929   2843.1044
    ## 1359                Singapore      Asia 1962 65.79800    1750200   3674.7356
    ## 1360                Singapore      Asia 1967 67.94600    1977600   4977.4185
    ## 1361                Singapore      Asia 1972 69.52100    2152400   8597.7562
    ## 1362                Singapore      Asia 1977 70.79500    2325300  11210.0895
    ## 1363                Singapore      Asia 1982 71.76000    2651869  15169.1611
    ## 1364                Singapore      Asia 1987 73.56000    2794552  18861.5308
    ## 1365                Singapore      Asia 1992 75.78800    3235865  24769.8912
    ## 1366                Singapore      Asia 1997 77.15800    3802309  33519.4766
    ## 1367                Singapore      Asia 2002 78.77000    4197776  36023.1054
    ## 1368                Singapore      Asia 2007 79.97200    4553009  47143.1796
    ## 1393                  Somalia    Africa 1952 32.97800    2526994   1135.7498
    ## 1394                  Somalia    Africa 1957 34.97700    2780415   1258.1474
    ## 1395                  Somalia    Africa 1962 36.98100    3080153   1369.4883
    ## 1396                  Somalia    Africa 1967 38.97700    3428839   1284.7332
    ## 1397                  Somalia    Africa 1972 40.97300    3840161   1254.5761
    ## 1398                  Somalia    Africa 1977 41.97400    4353666   1450.9925
    ## 1399                  Somalia    Africa 1982 42.95500    5828892   1176.8070
    ## 1400                  Somalia    Africa 1987 44.50100    6921858   1093.2450
    ## 1401                  Somalia    Africa 1992 39.65800    6099799    926.9603
    ## 1402                  Somalia    Africa 1997 43.79500    6633514    930.5964
    ## 1403                  Somalia    Africa 2002 45.93600    7753310    882.0818
    ## 1404                  Somalia    Africa 2007 48.15900    9118773    926.1411
    ## 1405             South Africa    Africa 1952 45.00900   14264935   4725.2955
    ## 1406             South Africa    Africa 1957 47.98500   16151549   5487.1042
    ## 1407             South Africa    Africa 1962 49.95100   18356657   5768.7297
    ## 1408             South Africa    Africa 1967 51.92700   20997321   7114.4780
    ## 1409             South Africa    Africa 1972 53.69600   23935810   7765.9626
    ## 1410             South Africa    Africa 1977 55.52700   27129932   8028.6514
    ## 1411             South Africa    Africa 1982 58.16100   31140029   8568.2662
    ## 1412             South Africa    Africa 1987 60.83400   35933379   7825.8234
    ## 1413             South Africa    Africa 1992 61.88800   39964159   7225.0693
    ## 1414             South Africa    Africa 1997 60.23600   42835005   7479.1882
    ## 1415             South Africa    Africa 2002 53.36500   44433622   7710.9464
    ## 1416             South Africa    Africa 2007 49.33900   43997828   9269.6578
    ## 1429                Sri Lanka      Asia 1952 57.59300    7982342   1083.5320
    ## 1430                Sri Lanka      Asia 1957 61.45600    9128546   1072.5466
    ## 1431                Sri Lanka      Asia 1962 62.19200   10421936   1074.4720
    ## 1432                Sri Lanka      Asia 1967 64.26600   11737396   1135.5143
    ## 1433                Sri Lanka      Asia 1972 65.04200   13016733   1213.3955
    ## 1434                Sri Lanka      Asia 1977 65.94900   14116836   1348.7757
    ## 1435                Sri Lanka      Asia 1982 68.75700   15410151   1648.0798
    ## 1436                Sri Lanka      Asia 1987 69.01100   16495304   1876.7668
    ## 1437                Sri Lanka      Asia 1992 70.37900   17587060   2153.7392
    ## 1438                Sri Lanka      Asia 1997 70.45700   18698655   2664.4773
    ## 1439                Sri Lanka      Asia 2002 70.81500   19576783   3015.3788
    ## 1440                Sri Lanka      Asia 2007 72.39600   20378239   3970.0954
    ## 1441                    Sudan    Africa 1952 38.63500    8504667   1615.9911
    ## 1442                    Sudan    Africa 1957 39.62400    9753392   1770.3371
    ## 1443                    Sudan    Africa 1962 40.87000   11183227   1959.5938
    ## 1444                    Sudan    Africa 1967 42.85800   12716129   1687.9976
    ## 1445                    Sudan    Africa 1972 45.08300   14597019   1659.6528
    ## 1446                    Sudan    Africa 1977 47.80000   17104986   2202.9884
    ## 1447                    Sudan    Africa 1982 50.33800   20367053   1895.5441
    ## 1448                    Sudan    Africa 1987 51.74400   24725960   1507.8192
    ## 1449                    Sudan    Africa 1992 53.55600   28227588   1492.1970
    ## 1450                    Sudan    Africa 1997 55.37300   32160729   1632.2108
    ## 1451                    Sudan    Africa 2002 56.36900   37090298   1993.3983
    ## 1452                    Sudan    Africa 2007 58.55600   42292929   2602.3950
    ## 1453                Swaziland    Africa 1952 41.40700     290243   1148.3766
    ## 1454                Swaziland    Africa 1957 43.42400     326741   1244.7084
    ## 1455                Swaziland    Africa 1962 44.99200     370006   1856.1821
    ## 1456                Swaziland    Africa 1967 46.63300     420690   2613.1017
    ## 1457                Swaziland    Africa 1972 49.55200     480105   3364.8366
    ## 1458                Swaziland    Africa 1977 52.53700     551425   3781.4106
    ## 1459                Swaziland    Africa 1982 55.56100     649901   3895.3840
    ## 1460                Swaziland    Africa 1987 57.67800     779348   3984.8398
    ## 1461                Swaziland    Africa 1992 58.47400     962344   3553.0224
    ## 1462                Swaziland    Africa 1997 54.28900    1054486   3876.7685
    ## 1463                Swaziland    Africa 2002 43.86900    1130269   4128.1169
    ## 1464                Swaziland    Africa 2007 39.61300    1133066   4513.4806
    ## 1489                    Syria      Asia 1952 45.88300    3661549   1643.4854
    ## 1490                    Syria      Asia 1957 48.28400    4149908   2117.2349
    ## 1491                    Syria      Asia 1962 50.30500    4834621   2193.0371
    ## 1492                    Syria      Asia 1967 53.65500    5680812   1881.9236
    ## 1493                    Syria      Asia 1972 57.29600    6701172   2571.4230
    ## 1494                    Syria      Asia 1977 61.19500    7932503   3195.4846
    ## 1495                    Syria      Asia 1982 64.59000    9410494   3761.8377
    ## 1496                    Syria      Asia 1987 66.97400   11242847   3116.7743
    ## 1497                    Syria      Asia 1992 69.24900   13219062   3340.5428
    ## 1498                    Syria      Asia 1997 71.52700   15081016   4014.2390
    ## 1499                    Syria      Asia 2002 73.05300   17155814   4090.9253
    ## 1500                    Syria      Asia 2007 74.14300   19314747   4184.5481
    ## 1501                   Taiwan      Asia 1952 58.50000    8550362   1206.9479
    ## 1502                   Taiwan      Asia 1957 62.40000   10164215   1507.8613
    ## 1503                   Taiwan      Asia 1962 65.20000   11918938   1822.8790
    ## 1504                   Taiwan      Asia 1967 67.50000   13648692   2643.8587
    ## 1505                   Taiwan      Asia 1972 69.39000   15226039   4062.5239
    ## 1506                   Taiwan      Asia 1977 70.59000   16785196   5596.5198
    ## 1507                   Taiwan      Asia 1982 72.16000   18501390   7426.3548
    ## 1508                   Taiwan      Asia 1987 73.40000   19757799  11054.5618
    ## 1509                   Taiwan      Asia 1992 74.26000   20686918  15215.6579
    ## 1510                   Taiwan      Asia 1997 75.25000   21628605  20206.8210
    ## 1511                   Taiwan      Asia 2002 76.99000   22454239  23235.4233
    ## 1512                   Taiwan      Asia 2007 78.40000   23174294  28718.2768
    ## 1513                 Tanzania    Africa 1952 41.21500    8322925    716.6501
    ## 1514                 Tanzania    Africa 1957 42.97400    9452826    698.5356
    ## 1515                 Tanzania    Africa 1962 44.24600   10863958    722.0038
    ## 1516                 Tanzania    Africa 1967 45.75700   12607312    848.2187
    ## 1517                 Tanzania    Africa 1972 47.62000   14706593    915.9851
    ## 1518                 Tanzania    Africa 1977 49.91900   17129565    962.4923
    ## 1519                 Tanzania    Africa 1982 50.60800   19844382    874.2426
    ## 1520                 Tanzania    Africa 1987 51.53500   23040630    831.8221
    ## 1521                 Tanzania    Africa 1992 50.44000   26605473    825.6825
    ## 1522                 Tanzania    Africa 1997 48.46600   30686889    789.1862
    ## 1523                 Tanzania    Africa 2002 49.65100   34593779    899.0742
    ## 1524                 Tanzania    Africa 2007 52.51700   38139640   1107.4822
    ## 1525                 Thailand      Asia 1952 50.84800   21289402    757.7974
    ## 1526                 Thailand      Asia 1957 53.63000   25041917    793.5774
    ## 1527                 Thailand      Asia 1962 56.06100   29263397   1002.1992
    ## 1528                 Thailand      Asia 1967 58.28500   34024249   1295.4607
    ## 1529                 Thailand      Asia 1972 60.40500   39276153   1524.3589
    ## 1530                 Thailand      Asia 1977 62.49400   44148285   1961.2246
    ## 1531                 Thailand      Asia 1982 64.59700   48827160   2393.2198
    ## 1532                 Thailand      Asia 1987 66.08400   52910342   2982.6538
    ## 1533                 Thailand      Asia 1992 67.29800   56667095   4616.8965
    ## 1534                 Thailand      Asia 1997 67.52100   60216677   5852.6255
    ## 1535                 Thailand      Asia 2002 68.56400   62806748   5913.1875
    ## 1536                 Thailand      Asia 2007 70.61600   65068149   7458.3963
    ## 1537                     Togo    Africa 1952 38.59600    1219113    859.8087
    ## 1538                     Togo    Africa 1957 41.20800    1357445    925.9083
    ## 1539                     Togo    Africa 1962 43.92200    1528098   1067.5348
    ## 1540                     Togo    Africa 1967 46.76900    1735550   1477.5968
    ## 1541                     Togo    Africa 1972 49.75900    2056351   1649.6602
    ## 1542                     Togo    Africa 1977 52.88700    2308582   1532.7770
    ## 1543                     Togo    Africa 1982 55.47100    2644765   1344.5780
    ## 1544                     Togo    Africa 1987 56.94100    3154264   1202.2014
    ## 1545                     Togo    Africa 1992 58.06100    3747553   1034.2989
    ## 1546                     Togo    Africa 1997 58.39000    4320890    982.2869
    ## 1547                     Togo    Africa 2002 57.56100    4977378    886.2206
    ## 1548                     Togo    Africa 2007 58.42000    5701579    882.9699
    ## 1549      Trinidad and Tobago  Americas 1952 59.10000     662850   3023.2719
    ## 1550      Trinidad and Tobago  Americas 1957 61.80000     764900   4100.3934
    ## 1551      Trinidad and Tobago  Americas 1962 64.90000     887498   4997.5240
    ## 1552      Trinidad and Tobago  Americas 1967 65.40000     960155   5621.3685
    ## 1553      Trinidad and Tobago  Americas 1972 65.90000     975199   6619.5514
    ## 1554      Trinidad and Tobago  Americas 1977 68.30000    1039009   7899.5542
    ## 1555      Trinidad and Tobago  Americas 1982 68.83200    1116479   9119.5286
    ## 1556      Trinidad and Tobago  Americas 1987 69.58200    1191336   7388.5978
    ## 1557      Trinidad and Tobago  Americas 1992 69.86200    1183669   7370.9909
    ## 1558      Trinidad and Tobago  Americas 1997 69.46500    1138101   8792.5731
    ## 1559      Trinidad and Tobago  Americas 2002 68.97600    1101832  11460.6002
    ## 1560      Trinidad and Tobago  Americas 2007 69.81900    1056608  18008.5092
    ## 1561                  Tunisia    Africa 1952 44.60000    3647735   1468.4756
    ## 1562                  Tunisia    Africa 1957 47.10000    3950849   1395.2325
    ## 1563                  Tunisia    Africa 1962 49.57900    4286552   1660.3032
    ## 1564                  Tunisia    Africa 1967 52.05300    4786986   1932.3602
    ## 1565                  Tunisia    Africa 1972 55.60200    5303507   2753.2860
    ## 1566                  Tunisia    Africa 1977 59.83700    6005061   3120.8768
    ## 1567                  Tunisia    Africa 1982 64.04800    6734098   3560.2332
    ## 1568                  Tunisia    Africa 1987 66.89400    7724976   3810.4193
    ## 1569                  Tunisia    Africa 1992 70.00100    8523077   4332.7202
    ## 1570                  Tunisia    Africa 1997 71.97300    9231669   4876.7986
    ## 1571                  Tunisia    Africa 2002 73.04200    9770575   5722.8957
    ## 1572                  Tunisia    Africa 2007 73.92300   10276158   7092.9230
    ## 1585                   Uganda    Africa 1952 39.97800    5824797    734.7535
    ## 1586                   Uganda    Africa 1957 42.57100    6675501    774.3711
    ## 1587                   Uganda    Africa 1962 45.34400    7688797    767.2717
    ## 1588                   Uganda    Africa 1967 48.05100    8900294    908.9185
    ## 1589                   Uganda    Africa 1972 51.01600   10190285    950.7359
    ## 1590                   Uganda    Africa 1977 50.35000   11457758    843.7331
    ## 1591                   Uganda    Africa 1982 49.84900   12939400    682.2662
    ## 1592                   Uganda    Africa 1987 51.50900   15283050    617.7244
    ## 1593                   Uganda    Africa 1992 48.82500   18252190    644.1708
    ## 1594                   Uganda    Africa 1997 44.57800   21210254    816.5591
    ## 1595                   Uganda    Africa 2002 47.81300   24739869    927.7210
    ## 1596                   Uganda    Africa 2007 51.54200   29170398   1056.3801
    ## 1609            United States  Americas 1952 68.44000  157553000  13990.4821
    ## 1610            United States  Americas 1957 69.49000  171984000  14847.1271
    ## 1611            United States  Americas 1962 70.21000  186538000  16173.1459
    ## 1612            United States  Americas 1967 70.76000  198712000  19530.3656
    ## 1613            United States  Americas 1972 71.34000  209896000  21806.0359
    ## 1614            United States  Americas 1977 73.38000  220239000  24072.6321
    ## 1615            United States  Americas 1982 74.65000  232187835  25009.5591
    ## 1616            United States  Americas 1987 75.02000  242803533  29884.3504
    ## 1617            United States  Americas 1992 76.09000  256894189  32003.9322
    ## 1618            United States  Americas 1997 76.81000  272911760  35767.4330
    ## 1619            United States  Americas 2002 77.31000  287675526  39097.0995
    ## 1620            United States  Americas 2007 78.24200  301139947  42951.6531
    ## 1621                  Uruguay  Americas 1952 66.07100    2252965   5716.7667
    ## 1622                  Uruguay  Americas 1957 67.04400    2424959   6150.7730
    ## 1623                  Uruguay  Americas 1962 68.25300    2598466   5603.3577
    ## 1624                  Uruguay  Americas 1967 68.46800    2748579   5444.6196
    ## 1625                  Uruguay  Americas 1972 68.67300    2829526   5703.4089
    ## 1626                  Uruguay  Americas 1977 69.48100    2873520   6504.3397
    ## 1627                  Uruguay  Americas 1982 70.80500    2953997   6920.2231
    ## 1628                  Uruguay  Americas 1987 71.91800    3045153   7452.3990
    ## 1629                  Uruguay  Americas 1992 72.75200    3149262   8137.0048
    ## 1630                  Uruguay  Americas 1997 74.22300    3262838   9230.2407
    ## 1631                  Uruguay  Americas 2002 75.30700    3363085   7727.0020
    ## 1632                  Uruguay  Americas 2007 76.38400    3447496  10611.4630
    ## 1633                Venezuela  Americas 1952 55.08800    5439568   7689.7998
    ## 1634                Venezuela  Americas 1957 57.90700    6702668   9802.4665
    ## 1635                Venezuela  Americas 1962 60.77000    8143375   8422.9742
    ## 1636                Venezuela  Americas 1967 63.47900    9709552   9541.4742
    ## 1637                Venezuela  Americas 1972 65.71200   11515649  10505.2597
    ## 1638                Venezuela  Americas 1977 67.45600   13503563  13143.9510
    ## 1639                Venezuela  Americas 1982 68.55700   15620766  11152.4101
    ## 1640                Venezuela  Americas 1987 70.19000   17910182   9883.5846
    ## 1641                Venezuela  Americas 1992 71.15000   20265563  10733.9263
    ## 1642                Venezuela  Americas 1997 72.14600   22374398  10165.4952
    ## 1643                Venezuela  Americas 2002 72.76600   24287670   8605.0478
    ## 1644                Venezuela  Americas 2007 73.74700   26084662  11415.8057
    ## 1645                  Vietnam      Asia 1952 40.41200   26246839    605.0665
    ## 1646                  Vietnam      Asia 1957 42.88700   28998543    676.2854
    ## 1647                  Vietnam      Asia 1962 45.36300   33796140    772.0492
    ## 1648                  Vietnam      Asia 1967 47.83800   39463910    637.1233
    ## 1649                  Vietnam      Asia 1972 50.25400   44655014    699.5016
    ## 1650                  Vietnam      Asia 1977 55.76400   50533506    713.5371
    ## 1651                  Vietnam      Asia 1982 58.81600   56142181    707.2358
    ## 1652                  Vietnam      Asia 1987 62.82000   62826491    820.7994
    ## 1653                  Vietnam      Asia 1992 67.66200   69940728    989.0231
    ## 1654                  Vietnam      Asia 1997 70.67200   76048996   1385.8968
    ## 1655                  Vietnam      Asia 2002 73.01700   80908147   1764.4567
    ## 1656                  Vietnam      Asia 2007 74.24900   85262356   2441.5764
    ## 1657       West Bank and Gaza      Asia 1952 43.16000    1030585   1515.5923
    ## 1658       West Bank and Gaza      Asia 1957 45.67100    1070439   1827.0677
    ## 1659       West Bank and Gaza      Asia 1962 48.12700    1133134   2198.9563
    ## 1660       West Bank and Gaza      Asia 1967 51.63100    1142636   2649.7150
    ## 1661       West Bank and Gaza      Asia 1972 56.53200    1089572   3133.4093
    ## 1662       West Bank and Gaza      Asia 1977 60.76500    1261091   3682.8315
    ## 1663       West Bank and Gaza      Asia 1982 64.40600    1425876   4336.0321
    ## 1664       West Bank and Gaza      Asia 1987 67.04600    1691210   5107.1974
    ## 1665       West Bank and Gaza      Asia 1992 69.71800    2104779   6017.6548
    ## 1666       West Bank and Gaza      Asia 1997 71.09600    2826046   7110.6676
    ## 1667       West Bank and Gaza      Asia 2002 72.37000    3389578   4515.4876
    ## 1668       West Bank and Gaza      Asia 2007 73.42200    4018332   3025.3498
    ## 1669              Yemen, Rep.      Asia 1952 32.54800    4963829    781.7176
    ## 1670              Yemen, Rep.      Asia 1957 33.97000    5498090    804.8305
    ## 1671              Yemen, Rep.      Asia 1962 35.18000    6120081    825.6232
    ## 1672              Yemen, Rep.      Asia 1967 36.98400    6740785    862.4421
    ## 1673              Yemen, Rep.      Asia 1972 39.84800    7407075   1265.0470
    ## 1674              Yemen, Rep.      Asia 1977 44.17500    8403990   1829.7652
    ## 1675              Yemen, Rep.      Asia 1982 49.11300    9657618   1977.5570
    ## 1676              Yemen, Rep.      Asia 1987 52.92200   11219340   1971.7415
    ## 1677              Yemen, Rep.      Asia 1992 55.59900   13367997   1879.4967
    ## 1678              Yemen, Rep.      Asia 1997 58.02000   15826497   2117.4845
    ## 1679              Yemen, Rep.      Asia 2002 60.30800   18701257   2234.8208
    ## 1680              Yemen, Rep.      Asia 2007 62.69800   22211743   2280.7699
    ## 1681                   Zambia    Africa 1952 42.03800    2672000   1147.3888
    ## 1682                   Zambia    Africa 1957 44.07700    3016000   1311.9568
    ## 1683                   Zambia    Africa 1962 46.02300    3421000   1452.7258
    ## 1684                   Zambia    Africa 1967 47.76800    3900000   1777.0773
    ## 1685                   Zambia    Africa 1972 50.10700    4506497   1773.4983
    ## 1686                   Zambia    Africa 1977 51.38600    5216550   1588.6883
    ## 1687                   Zambia    Africa 1982 51.82100    6100407   1408.6786
    ## 1688                   Zambia    Africa 1987 50.82100    7272406   1213.3151
    ## 1689                   Zambia    Africa 1992 46.10000    8381163   1210.8846
    ## 1690                   Zambia    Africa 1997 40.23800    9417789   1071.3538
    ## 1691                   Zambia    Africa 2002 39.19300   10595811   1071.6139
    ## 1692                   Zambia    Africa 2007 42.38400   11746035   1271.2116
    ## 1693                 Zimbabwe    Africa 1952 48.45100    3080907    406.8841
    ## 1694                 Zimbabwe    Africa 1957 50.46900    3646340    518.7643
    ## 1695                 Zimbabwe    Africa 1962 52.35800    4277736    527.2722
    ## 1696                 Zimbabwe    Africa 1967 53.99500    4995432    569.7951
    ## 1697                 Zimbabwe    Africa 1972 55.63500    5861135    799.3622
    ## 1698                 Zimbabwe    Africa 1977 57.67400    6642107    685.5877
    ## 1699                 Zimbabwe    Africa 1982 60.36300    7636524    788.8550
    ## 1700                 Zimbabwe    Africa 1987 62.35100    9216418    706.1573
    ## 1701                 Zimbabwe    Africa 1992 60.37700   10704340    693.4208
    ## 1702                 Zimbabwe    Africa 1997 46.80900   11404948    792.4500
    ## 1703                 Zimbabwe    Africa 2002 39.98900   11926563    672.0386
    ## 1704                 Zimbabwe    Africa 2007 43.48700   12311143    469.7093

``` r
tmp <- gapminder
tmp$pop[1:10] <- NA
tmp[tmp$pop < 1e6,]
```

    ##                    country continent year lifeExp    pop   gdpPercap
    ## NA                    <NA>      <NA>   NA      NA     NA          NA
    ## NA.1                  <NA>      <NA>   NA      NA     NA          NA
    ## NA.2                  <NA>      <NA>   NA      NA     NA          NA
    ## NA.3                  <NA>      <NA>   NA      NA     NA          NA
    ## NA.4                  <NA>      <NA>   NA      NA     NA          NA
    ## NA.5                  <NA>      <NA>   NA      NA     NA          NA
    ## NA.6                  <NA>      <NA>   NA      NA     NA          NA
    ## NA.7                  <NA>      <NA>   NA      NA     NA          NA
    ## NA.8                  <NA>      <NA>   NA      NA     NA          NA
    ## NA.9                  <NA>      <NA>   NA      NA     NA          NA
    ## 85                 Bahrain      Asia 1952  50.939 120447   9867.0848
    ## 86                 Bahrain      Asia 1957  53.832 138655  11635.7995
    ## 87                 Bahrain      Asia 1962  56.923 171863  12753.2751
    ## 88                 Bahrain      Asia 1967  59.923 202182  14804.6727
    ## 89                 Bahrain      Asia 1972  63.300 230800  18268.6584
    ## 90                 Bahrain      Asia 1977  65.593 297410  19340.1020
    ## 91                 Bahrain      Asia 1982  69.052 377967  19211.1473
    ## 92                 Bahrain      Asia 1987  70.750 454612  18524.0241
    ## 93                 Bahrain      Asia 1992  72.601 529491  19035.5792
    ## 94                 Bahrain      Asia 1997  73.925 598561  20292.0168
    ## 95                 Bahrain      Asia 2002  74.795 656397  23403.5593
    ## 96                 Bahrain      Asia 2007  75.635 708573  29796.0483
    ## 157               Botswana    Africa 1952  47.622 442308    851.2411
    ## 158               Botswana    Africa 1957  49.618 474639    918.2325
    ## 159               Botswana    Africa 1962  51.520 512764    983.6540
    ## 160               Botswana    Africa 1967  53.298 553541   1214.7093
    ## 161               Botswana    Africa 1972  56.024 619351   2263.6111
    ## 162               Botswana    Africa 1977  59.319 781472   3214.8578
    ## 163               Botswana    Africa 1982  61.484 970347   4551.1421
    ## 313                Comoros    Africa 1952  40.715 153936   1102.9909
    ## 314                Comoros    Africa 1957  42.460 170928   1211.1485
    ## 315                Comoros    Africa 1962  44.467 191689   1406.6483
    ## 316                Comoros    Africa 1967  46.472 217378   1876.0296
    ## 317                Comoros    Africa 1972  48.944 250027   1937.5777
    ## 318                Comoros    Africa 1977  50.939 304739   1172.6030
    ## 319                Comoros    Africa 1982  52.933 348643   1267.1001
    ## 320                Comoros    Africa 1987  54.926 395114   1315.9808
    ## 321                Comoros    Africa 1992  57.939 454429   1246.9074
    ## 322                Comoros    Africa 1997  60.660 527982   1173.6182
    ## 323                Comoros    Africa 2002  62.974 614382   1075.8116
    ## 324                Comoros    Africa 2007  65.152 710960    986.1479
    ## 337            Congo, Rep.    Africa 1952  42.111 854885   2125.6214
    ## 338            Congo, Rep.    Africa 1957  45.053 940458   2315.0566
    ## 349             Costa Rica  Americas 1952  57.206 926317   2627.0095
    ## 421               Djibouti    Africa 1952  34.812  63149   2669.5295
    ## 422               Djibouti    Africa 1957  37.328  71851   2864.9691
    ## 423               Djibouti    Africa 1962  39.693  89898   3020.9893
    ## 424               Djibouti    Africa 1967  42.074 127617   3020.0505
    ## 425               Djibouti    Africa 1972  44.366 178848   3694.2124
    ## 426               Djibouti    Africa 1977  46.519 228694   3081.7610
    ## 427               Djibouti    Africa 1982  48.812 305991   2879.4681
    ## 428               Djibouti    Africa 1987  50.040 311025   2880.1026
    ## 429               Djibouti    Africa 1992  51.604 384156   2377.1562
    ## 430               Djibouti    Africa 1997  53.157 417908   1895.0170
    ## 431               Djibouti    Africa 2002  53.373 447416   1908.2609
    ## 432               Djibouti    Africa 2007  54.791 496374   2082.4816
    ## 481      Equatorial Guinea    Africa 1952  34.482 216964    375.6431
    ## 482      Equatorial Guinea    Africa 1957  35.983 232922    426.0964
    ## 483      Equatorial Guinea    Africa 1962  37.485 249220    582.8420
    ## 484      Equatorial Guinea    Africa 1967  38.987 259864    915.5960
    ## 485      Equatorial Guinea    Africa 1972  40.516 277603    672.4123
    ## 486      Equatorial Guinea    Africa 1977  42.024 192675    958.5668
    ## 487      Equatorial Guinea    Africa 1982  43.662 285483    927.8253
    ## 488      Equatorial Guinea    Africa 1987  45.664 341244    966.8968
    ## 489      Equatorial Guinea    Africa 1992  47.545 387838   1132.0550
    ## 490      Equatorial Guinea    Africa 1997  48.245 439971   2814.4808
    ## 491      Equatorial Guinea    Africa 2002  49.348 495627   7703.4959
    ## 492      Equatorial Guinea    Africa 2007  51.579 551201  12154.0897
    ## 541                  Gabon    Africa 1952  37.003 420702   4293.4765
    ## 542                  Gabon    Africa 1957  38.999 434904   4976.1981
    ## 543                  Gabon    Africa 1962  40.489 455661   6631.4592
    ## 544                  Gabon    Africa 1967  44.598 489004   8358.7620
    ## 545                  Gabon    Africa 1972  48.690 537977  11401.9484
    ## 546                  Gabon    Africa 1977  52.790 706367  21745.5733
    ## 547                  Gabon    Africa 1982  56.564 753874  15113.3619
    ## 548                  Gabon    Africa 1987  60.190 880397  11864.4084
    ## 549                  Gabon    Africa 1992  61.366 985739  13522.1575
    ## 553                 Gambia    Africa 1952  30.000 284320    485.2307
    ## 554                 Gambia    Africa 1957  32.065 323150    520.9267
    ## 555                 Gambia    Africa 1962  33.896 374020    599.6503
    ## 556                 Gambia    Africa 1967  35.857 439593    734.7829
    ## 557                 Gambia    Africa 1972  38.308 517101    756.0868
    ## 558                 Gambia    Africa 1977  41.842 608274    884.7553
    ## 559                 Gambia    Africa 1982  45.580 715523    835.8096
    ## 560                 Gambia    Africa 1987  49.265 848406    611.6589
    ## 625          Guinea-Bissau    Africa 1952  32.500 580653    299.8503
    ## 626          Guinea-Bissau    Africa 1957  33.489 601095    431.7905
    ## 627          Guinea-Bissau    Africa 1962  34.488 627820    522.0344
    ## 628          Guinea-Bissau    Africa 1967  35.492 601287    715.5806
    ## 629          Guinea-Bissau    Africa 1972  36.486 625361    820.2246
    ## 630          Guinea-Bissau    Africa 1977  37.465 745228    764.7260
    ## 631          Guinea-Bissau    Africa 1982  39.327 825987    838.1240
    ## 632          Guinea-Bissau    Africa 1987  41.245 927524    736.4154
    ## 685                Iceland    Europe 1952  72.490 147962   7267.6884
    ## 686                Iceland    Europe 1957  73.470 165110   9244.0014
    ## 687                Iceland    Europe 1962  73.680 182053  10350.1591
    ## 688                Iceland    Europe 1967  73.730 198676  13319.8957
    ## 689                Iceland    Europe 1972  74.460 209275  15798.0636
    ## 690                Iceland    Europe 1977  76.110 221823  19654.9625
    ## 691                Iceland    Europe 1982  76.990 233997  23269.6075
    ## 692                Iceland    Europe 1987  77.230 244676  26923.2063
    ## 693                Iceland    Europe 1992  78.770 259012  25144.3920
    ## 694                Iceland    Europe 1997  78.950 271192  28061.0997
    ## 695                Iceland    Europe 2002  80.500 288030  31163.2020
    ## 696                Iceland    Europe 2007  81.757 301931  36180.7892
    ## 805                 Jordan      Asia 1952  43.158 607914   1546.9078
    ## 806                 Jordan      Asia 1957  45.669 746559   1886.0806
    ## 807                 Jordan      Asia 1962  48.126 933559   2348.0092
    ## 853                 Kuwait      Asia 1952  55.565 160000 108382.3529
    ## 854                 Kuwait      Asia 1957  58.033 212846 113523.1329
    ## 855                 Kuwait      Asia 1962  60.470 358266  95458.1118
    ## 856                 Kuwait      Asia 1967  64.624 575003  80894.8833
    ## 857                 Kuwait      Asia 1972  67.712 841934 109347.8670
    ## 877                Lesotho    Africa 1952  42.138 748747    298.8462
    ## 878                Lesotho    Africa 1957  45.047 813338    335.9971
    ## 879                Lesotho    Africa 1962  47.747 893143    411.8006
    ## 880                Lesotho    Africa 1967  48.492 996380    498.6390
    ## 889                Liberia    Africa 1952  38.480 863308    575.5730
    ## 890                Liberia    Africa 1957  39.486 975950    620.9700
    ## 973              Mauritius    Africa 1952  50.986 516556   1967.9557
    ## 974              Mauritius    Africa 1957  58.089 609816   2034.0380
    ## 975              Mauritius    Africa 1962  60.246 701016   2529.0675
    ## 976              Mauritius    Africa 1967  61.557 789309   2475.3876
    ## 977              Mauritius    Africa 1972  62.944 851334   2575.4842
    ## 978              Mauritius    Africa 1977  64.930 913025   3710.9830
    ## 979              Mauritius    Africa 1982  66.711 992040   3688.0377
    ## 997               Mongolia      Asia 1952  42.244 800663    786.5669
    ## 998               Mongolia      Asia 1957  45.248 882134    912.6626
    ## 1009            Montenegro    Europe 1952  59.164 413834   2647.5856
    ## 1010            Montenegro    Europe 1957  61.448 442829   3682.2599
    ## 1011            Montenegro    Europe 1962  63.728 474528   4649.5938
    ## 1012            Montenegro    Europe 1967  67.178 501035   5907.8509
    ## 1013            Montenegro    Europe 1972  70.636 527678   7778.4140
    ## 1014            Montenegro    Europe 1977  73.066 560073   9595.9299
    ## 1015            Montenegro    Europe 1982  74.101 562548  11222.5876
    ## 1016            Montenegro    Europe 1987  74.865 569473  11732.5102
    ## 1017            Montenegro    Europe 1992  75.435 621621   7003.3390
    ## 1018            Montenegro    Europe 1997  75.445 692651   6465.6133
    ## 1019            Montenegro    Europe 2002  73.981 720230   6557.1943
    ## 1020            Montenegro    Europe 2007  74.543 684736   9253.8961
    ## 1057               Namibia    Africa 1952  41.725 485831   2423.7804
    ## 1058               Namibia    Africa 1957  45.226 548080   2621.4481
    ## 1059               Namibia    Africa 1962  48.386 621392   3173.2156
    ## 1060               Namibia    Africa 1967  51.159 706640   3793.6948
    ## 1061               Namibia    Africa 1972  53.867 821782   3746.0809
    ## 1062               Namibia    Africa 1977  56.437 977026   3876.4860
    ## 1153                  Oman      Asia 1952  37.578 507833   1828.2303
    ## 1154                  Oman      Asia 1957  40.080 561977   2242.7466
    ## 1155                  Oman      Asia 1962  43.165 628164   2924.6381
    ## 1156                  Oman      Asia 1967  46.988 714775   4720.9427
    ## 1157                  Oman      Asia 1972  52.143 829050  10618.0385
    ## 1177                Panama  Americas 1952  55.191 940080   2480.3803
    ## 1261               Reunion    Africa 1952  52.724 257700   2718.8853
    ## 1262               Reunion    Africa 1957  55.090 308700   2769.4518
    ## 1263               Reunion    Africa 1962  57.666 358900   3173.7233
    ## 1264               Reunion    Africa 1967  60.542 414024   4021.1757
    ## 1265               Reunion    Africa 1972  64.274 461633   5047.6586
    ## 1266               Reunion    Africa 1977  67.064 492095   4319.8041
    ## 1267               Reunion    Africa 1982  69.885 517810   5267.2194
    ## 1268               Reunion    Africa 1987  71.913 562035   5303.3775
    ## 1269               Reunion    Africa 1992  73.615 622191   6101.2558
    ## 1270               Reunion    Africa 1997  74.772 684810   6071.9414
    ## 1271               Reunion    Africa 2002  75.744 743981   6316.1652
    ## 1272               Reunion    Africa 2007  76.442 798094   7670.1226
    ## 1297 Sao Tome and Principe    Africa 1952  46.471  60011    879.5836
    ## 1298 Sao Tome and Principe    Africa 1957  48.945  61325    860.7369
    ## 1299 Sao Tome and Principe    Africa 1962  51.893  65345   1071.5511
    ## 1300 Sao Tome and Principe    Africa 1967  54.425  70787   1384.8406
    ## 1301 Sao Tome and Principe    Africa 1972  56.480  76595   1532.9853
    ## 1302 Sao Tome and Principe    Africa 1977  58.550  86796   1737.5617
    ## 1303 Sao Tome and Principe    Africa 1982  60.351  98593   1890.2181
    ## 1304 Sao Tome and Principe    Africa 1987  61.728 110812   1516.5255
    ## 1305 Sao Tome and Principe    Africa 1992  62.742 125911   1428.7778
    ## 1306 Sao Tome and Principe    Africa 1997  63.306 145608   1339.0760
    ## 1307 Sao Tome and Principe    Africa 2002  64.337 170372   1353.0924
    ## 1308 Sao Tome and Principe    Africa 2007  65.528 199579   1598.4351
    ## 1453             Swaziland    Africa 1952  41.407 290243   1148.3766
    ## 1454             Swaziland    Africa 1957  43.424 326741   1244.7084
    ## 1455             Swaziland    Africa 1962  44.992 370006   1856.1821
    ## 1456             Swaziland    Africa 1967  46.633 420690   2613.1017
    ## 1457             Swaziland    Africa 1972  49.552 480105   3364.8366
    ## 1458             Swaziland    Africa 1977  52.537 551425   3781.4106
    ## 1459             Swaziland    Africa 1982  55.561 649901   3895.3840
    ## 1460             Swaziland    Africa 1987  57.678 779348   3984.8398
    ## 1461             Swaziland    Africa 1992  58.474 962344   3553.0224
    ## 1549   Trinidad and Tobago  Americas 1952  59.100 662850   3023.2719
    ## 1550   Trinidad and Tobago  Americas 1957  61.800 764900   4100.3934
    ## 1551   Trinidad and Tobago  Americas 1962  64.900 887498   4997.5240
    ## 1552   Trinidad and Tobago  Americas 1967  65.400 960155   5621.3685
    ## 1553   Trinidad and Tobago  Americas 1972  65.900 975199   6619.5514

``` r
tmp[which(tmp$pop < 1e6),]
```

    ##                    country continent year lifeExp    pop   gdpPercap
    ## 85                 Bahrain      Asia 1952  50.939 120447   9867.0848
    ## 86                 Bahrain      Asia 1957  53.832 138655  11635.7995
    ## 87                 Bahrain      Asia 1962  56.923 171863  12753.2751
    ## 88                 Bahrain      Asia 1967  59.923 202182  14804.6727
    ## 89                 Bahrain      Asia 1972  63.300 230800  18268.6584
    ## 90                 Bahrain      Asia 1977  65.593 297410  19340.1020
    ## 91                 Bahrain      Asia 1982  69.052 377967  19211.1473
    ## 92                 Bahrain      Asia 1987  70.750 454612  18524.0241
    ## 93                 Bahrain      Asia 1992  72.601 529491  19035.5792
    ## 94                 Bahrain      Asia 1997  73.925 598561  20292.0168
    ## 95                 Bahrain      Asia 2002  74.795 656397  23403.5593
    ## 96                 Bahrain      Asia 2007  75.635 708573  29796.0483
    ## 157               Botswana    Africa 1952  47.622 442308    851.2411
    ## 158               Botswana    Africa 1957  49.618 474639    918.2325
    ## 159               Botswana    Africa 1962  51.520 512764    983.6540
    ## 160               Botswana    Africa 1967  53.298 553541   1214.7093
    ## 161               Botswana    Africa 1972  56.024 619351   2263.6111
    ## 162               Botswana    Africa 1977  59.319 781472   3214.8578
    ## 163               Botswana    Africa 1982  61.484 970347   4551.1421
    ## 313                Comoros    Africa 1952  40.715 153936   1102.9909
    ## 314                Comoros    Africa 1957  42.460 170928   1211.1485
    ## 315                Comoros    Africa 1962  44.467 191689   1406.6483
    ## 316                Comoros    Africa 1967  46.472 217378   1876.0296
    ## 317                Comoros    Africa 1972  48.944 250027   1937.5777
    ## 318                Comoros    Africa 1977  50.939 304739   1172.6030
    ## 319                Comoros    Africa 1982  52.933 348643   1267.1001
    ## 320                Comoros    Africa 1987  54.926 395114   1315.9808
    ## 321                Comoros    Africa 1992  57.939 454429   1246.9074
    ## 322                Comoros    Africa 1997  60.660 527982   1173.6182
    ## 323                Comoros    Africa 2002  62.974 614382   1075.8116
    ## 324                Comoros    Africa 2007  65.152 710960    986.1479
    ## 337            Congo, Rep.    Africa 1952  42.111 854885   2125.6214
    ## 338            Congo, Rep.    Africa 1957  45.053 940458   2315.0566
    ## 349             Costa Rica  Americas 1952  57.206 926317   2627.0095
    ## 421               Djibouti    Africa 1952  34.812  63149   2669.5295
    ## 422               Djibouti    Africa 1957  37.328  71851   2864.9691
    ## 423               Djibouti    Africa 1962  39.693  89898   3020.9893
    ## 424               Djibouti    Africa 1967  42.074 127617   3020.0505
    ## 425               Djibouti    Africa 1972  44.366 178848   3694.2124
    ## 426               Djibouti    Africa 1977  46.519 228694   3081.7610
    ## 427               Djibouti    Africa 1982  48.812 305991   2879.4681
    ## 428               Djibouti    Africa 1987  50.040 311025   2880.1026
    ## 429               Djibouti    Africa 1992  51.604 384156   2377.1562
    ## 430               Djibouti    Africa 1997  53.157 417908   1895.0170
    ## 431               Djibouti    Africa 2002  53.373 447416   1908.2609
    ## 432               Djibouti    Africa 2007  54.791 496374   2082.4816
    ## 481      Equatorial Guinea    Africa 1952  34.482 216964    375.6431
    ## 482      Equatorial Guinea    Africa 1957  35.983 232922    426.0964
    ## 483      Equatorial Guinea    Africa 1962  37.485 249220    582.8420
    ## 484      Equatorial Guinea    Africa 1967  38.987 259864    915.5960
    ## 485      Equatorial Guinea    Africa 1972  40.516 277603    672.4123
    ## 486      Equatorial Guinea    Africa 1977  42.024 192675    958.5668
    ## 487      Equatorial Guinea    Africa 1982  43.662 285483    927.8253
    ## 488      Equatorial Guinea    Africa 1987  45.664 341244    966.8968
    ## 489      Equatorial Guinea    Africa 1992  47.545 387838   1132.0550
    ## 490      Equatorial Guinea    Africa 1997  48.245 439971   2814.4808
    ## 491      Equatorial Guinea    Africa 2002  49.348 495627   7703.4959
    ## 492      Equatorial Guinea    Africa 2007  51.579 551201  12154.0897
    ## 541                  Gabon    Africa 1952  37.003 420702   4293.4765
    ## 542                  Gabon    Africa 1957  38.999 434904   4976.1981
    ## 543                  Gabon    Africa 1962  40.489 455661   6631.4592
    ## 544                  Gabon    Africa 1967  44.598 489004   8358.7620
    ## 545                  Gabon    Africa 1972  48.690 537977  11401.9484
    ## 546                  Gabon    Africa 1977  52.790 706367  21745.5733
    ## 547                  Gabon    Africa 1982  56.564 753874  15113.3619
    ## 548                  Gabon    Africa 1987  60.190 880397  11864.4084
    ## 549                  Gabon    Africa 1992  61.366 985739  13522.1575
    ## 553                 Gambia    Africa 1952  30.000 284320    485.2307
    ## 554                 Gambia    Africa 1957  32.065 323150    520.9267
    ## 555                 Gambia    Africa 1962  33.896 374020    599.6503
    ## 556                 Gambia    Africa 1967  35.857 439593    734.7829
    ## 557                 Gambia    Africa 1972  38.308 517101    756.0868
    ## 558                 Gambia    Africa 1977  41.842 608274    884.7553
    ## 559                 Gambia    Africa 1982  45.580 715523    835.8096
    ## 560                 Gambia    Africa 1987  49.265 848406    611.6589
    ## 625          Guinea-Bissau    Africa 1952  32.500 580653    299.8503
    ## 626          Guinea-Bissau    Africa 1957  33.489 601095    431.7905
    ## 627          Guinea-Bissau    Africa 1962  34.488 627820    522.0344
    ## 628          Guinea-Bissau    Africa 1967  35.492 601287    715.5806
    ## 629          Guinea-Bissau    Africa 1972  36.486 625361    820.2246
    ## 630          Guinea-Bissau    Africa 1977  37.465 745228    764.7260
    ## 631          Guinea-Bissau    Africa 1982  39.327 825987    838.1240
    ## 632          Guinea-Bissau    Africa 1987  41.245 927524    736.4154
    ## 685                Iceland    Europe 1952  72.490 147962   7267.6884
    ## 686                Iceland    Europe 1957  73.470 165110   9244.0014
    ## 687                Iceland    Europe 1962  73.680 182053  10350.1591
    ## 688                Iceland    Europe 1967  73.730 198676  13319.8957
    ## 689                Iceland    Europe 1972  74.460 209275  15798.0636
    ## 690                Iceland    Europe 1977  76.110 221823  19654.9625
    ## 691                Iceland    Europe 1982  76.990 233997  23269.6075
    ## 692                Iceland    Europe 1987  77.230 244676  26923.2063
    ## 693                Iceland    Europe 1992  78.770 259012  25144.3920
    ## 694                Iceland    Europe 1997  78.950 271192  28061.0997
    ## 695                Iceland    Europe 2002  80.500 288030  31163.2020
    ## 696                Iceland    Europe 2007  81.757 301931  36180.7892
    ## 805                 Jordan      Asia 1952  43.158 607914   1546.9078
    ## 806                 Jordan      Asia 1957  45.669 746559   1886.0806
    ## 807                 Jordan      Asia 1962  48.126 933559   2348.0092
    ## 853                 Kuwait      Asia 1952  55.565 160000 108382.3529
    ## 854                 Kuwait      Asia 1957  58.033 212846 113523.1329
    ## 855                 Kuwait      Asia 1962  60.470 358266  95458.1118
    ## 856                 Kuwait      Asia 1967  64.624 575003  80894.8833
    ## 857                 Kuwait      Asia 1972  67.712 841934 109347.8670
    ## 877                Lesotho    Africa 1952  42.138 748747    298.8462
    ## 878                Lesotho    Africa 1957  45.047 813338    335.9971
    ## 879                Lesotho    Africa 1962  47.747 893143    411.8006
    ## 880                Lesotho    Africa 1967  48.492 996380    498.6390
    ## 889                Liberia    Africa 1952  38.480 863308    575.5730
    ## 890                Liberia    Africa 1957  39.486 975950    620.9700
    ## 973              Mauritius    Africa 1952  50.986 516556   1967.9557
    ## 974              Mauritius    Africa 1957  58.089 609816   2034.0380
    ## 975              Mauritius    Africa 1962  60.246 701016   2529.0675
    ## 976              Mauritius    Africa 1967  61.557 789309   2475.3876
    ## 977              Mauritius    Africa 1972  62.944 851334   2575.4842
    ## 978              Mauritius    Africa 1977  64.930 913025   3710.9830
    ## 979              Mauritius    Africa 1982  66.711 992040   3688.0377
    ## 997               Mongolia      Asia 1952  42.244 800663    786.5669
    ## 998               Mongolia      Asia 1957  45.248 882134    912.6626
    ## 1009            Montenegro    Europe 1952  59.164 413834   2647.5856
    ## 1010            Montenegro    Europe 1957  61.448 442829   3682.2599
    ## 1011            Montenegro    Europe 1962  63.728 474528   4649.5938
    ## 1012            Montenegro    Europe 1967  67.178 501035   5907.8509
    ## 1013            Montenegro    Europe 1972  70.636 527678   7778.4140
    ## 1014            Montenegro    Europe 1977  73.066 560073   9595.9299
    ## 1015            Montenegro    Europe 1982  74.101 562548  11222.5876
    ## 1016            Montenegro    Europe 1987  74.865 569473  11732.5102
    ## 1017            Montenegro    Europe 1992  75.435 621621   7003.3390
    ## 1018            Montenegro    Europe 1997  75.445 692651   6465.6133
    ## 1019            Montenegro    Europe 2002  73.981 720230   6557.1943
    ## 1020            Montenegro    Europe 2007  74.543 684736   9253.8961
    ## 1057               Namibia    Africa 1952  41.725 485831   2423.7804
    ## 1058               Namibia    Africa 1957  45.226 548080   2621.4481
    ## 1059               Namibia    Africa 1962  48.386 621392   3173.2156
    ## 1060               Namibia    Africa 1967  51.159 706640   3793.6948
    ## 1061               Namibia    Africa 1972  53.867 821782   3746.0809
    ## 1062               Namibia    Africa 1977  56.437 977026   3876.4860
    ## 1153                  Oman      Asia 1952  37.578 507833   1828.2303
    ## 1154                  Oman      Asia 1957  40.080 561977   2242.7466
    ## 1155                  Oman      Asia 1962  43.165 628164   2924.6381
    ## 1156                  Oman      Asia 1967  46.988 714775   4720.9427
    ## 1157                  Oman      Asia 1972  52.143 829050  10618.0385
    ## 1177                Panama  Americas 1952  55.191 940080   2480.3803
    ## 1261               Reunion    Africa 1952  52.724 257700   2718.8853
    ## 1262               Reunion    Africa 1957  55.090 308700   2769.4518
    ## 1263               Reunion    Africa 1962  57.666 358900   3173.7233
    ## 1264               Reunion    Africa 1967  60.542 414024   4021.1757
    ## 1265               Reunion    Africa 1972  64.274 461633   5047.6586
    ## 1266               Reunion    Africa 1977  67.064 492095   4319.8041
    ## 1267               Reunion    Africa 1982  69.885 517810   5267.2194
    ## 1268               Reunion    Africa 1987  71.913 562035   5303.3775
    ## 1269               Reunion    Africa 1992  73.615 622191   6101.2558
    ## 1270               Reunion    Africa 1997  74.772 684810   6071.9414
    ## 1271               Reunion    Africa 2002  75.744 743981   6316.1652
    ## 1272               Reunion    Africa 2007  76.442 798094   7670.1226
    ## 1297 Sao Tome and Principe    Africa 1952  46.471  60011    879.5836
    ## 1298 Sao Tome and Principe    Africa 1957  48.945  61325    860.7369
    ## 1299 Sao Tome and Principe    Africa 1962  51.893  65345   1071.5511
    ## 1300 Sao Tome and Principe    Africa 1967  54.425  70787   1384.8406
    ## 1301 Sao Tome and Principe    Africa 1972  56.480  76595   1532.9853
    ## 1302 Sao Tome and Principe    Africa 1977  58.550  86796   1737.5617
    ## 1303 Sao Tome and Principe    Africa 1982  60.351  98593   1890.2181
    ## 1304 Sao Tome and Principe    Africa 1987  61.728 110812   1516.5255
    ## 1305 Sao Tome and Principe    Africa 1992  62.742 125911   1428.7778
    ## 1306 Sao Tome and Principe    Africa 1997  63.306 145608   1339.0760
    ## 1307 Sao Tome and Principe    Africa 2002  64.337 170372   1353.0924
    ## 1308 Sao Tome and Principe    Africa 2007  65.528 199579   1598.4351
    ## 1453             Swaziland    Africa 1952  41.407 290243   1148.3766
    ## 1454             Swaziland    Africa 1957  43.424 326741   1244.7084
    ## 1455             Swaziland    Africa 1962  44.992 370006   1856.1821
    ## 1456             Swaziland    Africa 1967  46.633 420690   2613.1017
    ## 1457             Swaziland    Africa 1972  49.552 480105   3364.8366
    ## 1458             Swaziland    Africa 1977  52.537 551425   3781.4106
    ## 1459             Swaziland    Africa 1982  55.561 649901   3895.3840
    ## 1460             Swaziland    Africa 1987  57.678 779348   3984.8398
    ## 1461             Swaziland    Africa 1992  58.474 962344   3553.0224
    ## 1549   Trinidad and Tobago  Americas 1952  59.100 662850   3023.2719
    ## 1550   Trinidad and Tobago  Americas 1957  61.800 764900   4100.3934
    ## 1551   Trinidad and Tobago  Americas 1962  64.900 887498   4997.5240
    ## 1552   Trinidad and Tobago  Americas 1967  65.400 960155   5621.3685
    ## 1553   Trinidad and Tobago  Americas 1972  65.900 975199   6619.5514

``` r
gapminder_extra <- gapminder
gapminder_extra$PopInMillions <- gapminder_extra$pop / 1000000
gapminder_extra$lifeExp <- round(gapminder_extra$lifeExp)
gapminder_extra
```

    ##                       country continent year lifeExp        pop   gdpPercap
    ## 1                 Afghanistan      Asia 1952      29    8425333    779.4453
    ## 2                 Afghanistan      Asia 1957      30    9240934    820.8530
    ## 3                 Afghanistan      Asia 1962      32   10267083    853.1007
    ## 4                 Afghanistan      Asia 1967      34   11537966    836.1971
    ## 5                 Afghanistan      Asia 1972      36   13079460    739.9811
    ## 6                 Afghanistan      Asia 1977      38   14880372    786.1134
    ## 7                 Afghanistan      Asia 1982      40   12881816    978.0114
    ## 8                 Afghanistan      Asia 1987      41   13867957    852.3959
    ## 9                 Afghanistan      Asia 1992      42   16317921    649.3414
    ## 10                Afghanistan      Asia 1997      42   22227415    635.3414
    ## 11                Afghanistan      Asia 2002      42   25268405    726.7341
    ## 12                Afghanistan      Asia 2007      44   31889923    974.5803
    ## 13                    Albania    Europe 1952      55    1282697   1601.0561
    ## 14                    Albania    Europe 1957      59    1476505   1942.2842
    ## 15                    Albania    Europe 1962      65    1728137   2312.8890
    ## 16                    Albania    Europe 1967      66    1984060   2760.1969
    ## 17                    Albania    Europe 1972      68    2263554   3313.4222
    ## 18                    Albania    Europe 1977      69    2509048   3533.0039
    ## 19                    Albania    Europe 1982      70    2780097   3630.8807
    ## 20                    Albania    Europe 1987      72    3075321   3738.9327
    ## 21                    Albania    Europe 1992      72    3326498   2497.4379
    ## 22                    Albania    Europe 1997      73    3428038   3193.0546
    ## 23                    Albania    Europe 2002      76    3508512   4604.2117
    ## 24                    Albania    Europe 2007      76    3600523   5937.0295
    ## 25                    Algeria    Africa 1952      43    9279525   2449.0082
    ## 26                    Algeria    Africa 1957      46   10270856   3013.9760
    ## 27                    Algeria    Africa 1962      48   11000948   2550.8169
    ## 28                    Algeria    Africa 1967      51   12760499   3246.9918
    ## 29                    Algeria    Africa 1972      55   14760787   4182.6638
    ## 30                    Algeria    Africa 1977      58   17152804   4910.4168
    ## 31                    Algeria    Africa 1982      61   20033753   5745.1602
    ## 32                    Algeria    Africa 1987      66   23254956   5681.3585
    ## 33                    Algeria    Africa 1992      68   26298373   5023.2166
    ## 34                    Algeria    Africa 1997      69   29072015   4797.2951
    ## 35                    Algeria    Africa 2002      71   31287142   5288.0404
    ## 36                    Algeria    Africa 2007      72   33333216   6223.3675
    ## 37                     Angola    Africa 1952      30    4232095   3520.6103
    ## 38                     Angola    Africa 1957      32    4561361   3827.9405
    ## 39                     Angola    Africa 1962      34    4826015   4269.2767
    ## 40                     Angola    Africa 1967      36    5247469   5522.7764
    ## 41                     Angola    Africa 1972      38    5894858   5473.2880
    ## 42                     Angola    Africa 1977      39    6162675   3008.6474
    ## 43                     Angola    Africa 1982      40    7016384   2756.9537
    ## 44                     Angola    Africa 1987      40    7874230   2430.2083
    ## 45                     Angola    Africa 1992      41    8735988   2627.8457
    ## 46                     Angola    Africa 1997      41    9875024   2277.1409
    ## 47                     Angola    Africa 2002      41   10866106   2773.2873
    ## 48                     Angola    Africa 2007      43   12420476   4797.2313
    ## 49                  Argentina  Americas 1952      62   17876956   5911.3151
    ## 50                  Argentina  Americas 1957      64   19610538   6856.8562
    ## 51                  Argentina  Americas 1962      65   21283783   7133.1660
    ## 52                  Argentina  Americas 1967      66   22934225   8052.9530
    ## 53                  Argentina  Americas 1972      67   24779799   9443.0385
    ## 54                  Argentina  Americas 1977      68   26983828  10079.0267
    ## 55                  Argentina  Americas 1982      70   29341374   8997.8974
    ## 56                  Argentina  Americas 1987      71   31620918   9139.6714
    ## 57                  Argentina  Americas 1992      72   33958947   9308.4187
    ## 58                  Argentina  Americas 1997      73   36203463  10967.2820
    ## 59                  Argentina  Americas 2002      74   38331121   8797.6407
    ## 60                  Argentina  Americas 2007      75   40301927  12779.3796
    ## 61                  Australia   Oceania 1952      69    8691212  10039.5956
    ## 62                  Australia   Oceania 1957      70    9712569  10949.6496
    ## 63                  Australia   Oceania 1962      71   10794968  12217.2269
    ## 64                  Australia   Oceania 1967      71   11872264  14526.1246
    ## 65                  Australia   Oceania 1972      72   13177000  16788.6295
    ## 66                  Australia   Oceania 1977      73   14074100  18334.1975
    ## 67                  Australia   Oceania 1982      75   15184200  19477.0093
    ## 68                  Australia   Oceania 1987      76   16257249  21888.8890
    ## 69                  Australia   Oceania 1992      78   17481977  23424.7668
    ## 70                  Australia   Oceania 1997      79   18565243  26997.9366
    ## 71                  Australia   Oceania 2002      80   19546792  30687.7547
    ## 72                  Australia   Oceania 2007      81   20434176  34435.3674
    ## 73                    Austria    Europe 1952      67    6927772   6137.0765
    ## 74                    Austria    Europe 1957      67    6965860   8842.5980
    ## 75                    Austria    Europe 1962      70    7129864  10750.7211
    ## 76                    Austria    Europe 1967      70    7376998  12834.6024
    ## 77                    Austria    Europe 1972      71    7544201  16661.6256
    ## 78                    Austria    Europe 1977      72    7568430  19749.4223
    ## 79                    Austria    Europe 1982      73    7574613  21597.0836
    ## 80                    Austria    Europe 1987      75    7578903  23687.8261
    ## 81                    Austria    Europe 1992      76    7914969  27042.0187
    ## 82                    Austria    Europe 1997      78    8069876  29095.9207
    ## 83                    Austria    Europe 2002      79    8148312  32417.6077
    ## 84                    Austria    Europe 2007      80    8199783  36126.4927
    ## 85                    Bahrain      Asia 1952      51     120447   9867.0848
    ## 86                    Bahrain      Asia 1957      54     138655  11635.7995
    ## 87                    Bahrain      Asia 1962      57     171863  12753.2751
    ## 88                    Bahrain      Asia 1967      60     202182  14804.6727
    ## 89                    Bahrain      Asia 1972      63     230800  18268.6584
    ## 90                    Bahrain      Asia 1977      66     297410  19340.1020
    ## 91                    Bahrain      Asia 1982      69     377967  19211.1473
    ## 92                    Bahrain      Asia 1987      71     454612  18524.0241
    ## 93                    Bahrain      Asia 1992      73     529491  19035.5792
    ## 94                    Bahrain      Asia 1997      74     598561  20292.0168
    ## 95                    Bahrain      Asia 2002      75     656397  23403.5593
    ## 96                    Bahrain      Asia 2007      76     708573  29796.0483
    ## 97                 Bangladesh      Asia 1952      37   46886859    684.2442
    ## 98                 Bangladesh      Asia 1957      39   51365468    661.6375
    ## 99                 Bangladesh      Asia 1962      41   56839289    686.3416
    ## 100                Bangladesh      Asia 1967      43   62821884    721.1861
    ## 101                Bangladesh      Asia 1972      45   70759295    630.2336
    ## 102                Bangladesh      Asia 1977      47   80428306    659.8772
    ## 103                Bangladesh      Asia 1982      50   93074406    676.9819
    ## 104                Bangladesh      Asia 1987      53  103764241    751.9794
    ## 105                Bangladesh      Asia 1992      56  113704579    837.8102
    ## 106                Bangladesh      Asia 1997      59  123315288    972.7700
    ## 107                Bangladesh      Asia 2002      62  135656790   1136.3904
    ## 108                Bangladesh      Asia 2007      64  150448339   1391.2538
    ## 109                   Belgium    Europe 1952      68    8730405   8343.1051
    ## 110                   Belgium    Europe 1957      69    8989111   9714.9606
    ## 111                   Belgium    Europe 1962      70    9218400  10991.2068
    ## 112                   Belgium    Europe 1967      71    9556500  13149.0412
    ## 113                   Belgium    Europe 1972      71    9709100  16672.1436
    ## 114                   Belgium    Europe 1977      73    9821800  19117.9745
    ## 115                   Belgium    Europe 1982      74    9856303  20979.8459
    ## 116                   Belgium    Europe 1987      75    9870200  22525.5631
    ## 117                   Belgium    Europe 1992      76   10045622  25575.5707
    ## 118                   Belgium    Europe 1997      78   10199787  27561.1966
    ## 119                   Belgium    Europe 2002      78   10311970  30485.8838
    ## 120                   Belgium    Europe 2007      79   10392226  33692.6051
    ## 121                     Benin    Africa 1952      38    1738315   1062.7522
    ## 122                     Benin    Africa 1957      40    1925173    959.6011
    ## 123                     Benin    Africa 1962      43    2151895    949.4991
    ## 124                     Benin    Africa 1967      45    2427334   1035.8314
    ## 125                     Benin    Africa 1972      47    2761407   1085.7969
    ## 126                     Benin    Africa 1977      49    3168267   1029.1613
    ## 127                     Benin    Africa 1982      51    3641603   1277.8976
    ## 128                     Benin    Africa 1987      52    4243788   1225.8560
    ## 129                     Benin    Africa 1992      54    4981671   1191.2077
    ## 130                     Benin    Africa 1997      55    6066080   1232.9753
    ## 131                     Benin    Africa 2002      54    7026113   1372.8779
    ## 132                     Benin    Africa 2007      57    8078314   1441.2849
    ## 133                   Bolivia  Americas 1952      40    2883315   2677.3263
    ## 134                   Bolivia  Americas 1957      42    3211738   2127.6863
    ## 135                   Bolivia  Americas 1962      43    3593918   2180.9725
    ## 136                   Bolivia  Americas 1967      45    4040665   2586.8861
    ## 137                   Bolivia  Americas 1972      47    4565872   2980.3313
    ## 138                   Bolivia  Americas 1977      50    5079716   3548.0978
    ## 139                   Bolivia  Americas 1982      54    5642224   3156.5105
    ## 140                   Bolivia  Americas 1987      57    6156369   2753.6915
    ## 141                   Bolivia  Americas 1992      60    6893451   2961.6997
    ## 142                   Bolivia  Americas 1997      62    7693188   3326.1432
    ## 143                   Bolivia  Americas 2002      64    8445134   3413.2627
    ## 144                   Bolivia  Americas 2007      66    9119152   3822.1371
    ## 145    Bosnia and Herzegovina    Europe 1952      54    2791000    973.5332
    ## 146    Bosnia and Herzegovina    Europe 1957      58    3076000   1353.9892
    ## 147    Bosnia and Herzegovina    Europe 1962      62    3349000   1709.6837
    ## 148    Bosnia and Herzegovina    Europe 1967      65    3585000   2172.3524
    ## 149    Bosnia and Herzegovina    Europe 1972      67    3819000   2860.1698
    ## 150    Bosnia and Herzegovina    Europe 1977      70    4086000   3528.4813
    ## 151    Bosnia and Herzegovina    Europe 1982      71    4172693   4126.6132
    ## 152    Bosnia and Herzegovina    Europe 1987      71    4338977   4314.1148
    ## 153    Bosnia and Herzegovina    Europe 1992      72    4256013   2546.7814
    ## 154    Bosnia and Herzegovina    Europe 1997      73    3607000   4766.3559
    ## 155    Bosnia and Herzegovina    Europe 2002      74    4165416   6018.9752
    ## 156    Bosnia and Herzegovina    Europe 2007      75    4552198   7446.2988
    ## 157                  Botswana    Africa 1952      48     442308    851.2411
    ## 158                  Botswana    Africa 1957      50     474639    918.2325
    ## 159                  Botswana    Africa 1962      52     512764    983.6540
    ## 160                  Botswana    Africa 1967      53     553541   1214.7093
    ## 161                  Botswana    Africa 1972      56     619351   2263.6111
    ## 162                  Botswana    Africa 1977      59     781472   3214.8578
    ## 163                  Botswana    Africa 1982      61     970347   4551.1421
    ## 164                  Botswana    Africa 1987      64    1151184   6205.8839
    ## 165                  Botswana    Africa 1992      63    1342614   7954.1116
    ## 166                  Botswana    Africa 1997      53    1536536   8647.1423
    ## 167                  Botswana    Africa 2002      47    1630347  11003.6051
    ## 168                  Botswana    Africa 2007      51    1639131  12569.8518
    ## 169                    Brazil  Americas 1952      51   56602560   2108.9444
    ## 170                    Brazil  Americas 1957      53   65551171   2487.3660
    ## 171                    Brazil  Americas 1962      56   76039390   3336.5858
    ## 172                    Brazil  Americas 1967      58   88049823   3429.8644
    ## 173                    Brazil  Americas 1972      60  100840058   4985.7115
    ## 174                    Brazil  Americas 1977      61  114313951   6660.1187
    ## 175                    Brazil  Americas 1982      63  128962939   7030.8359
    ## 176                    Brazil  Americas 1987      65  142938076   7807.0958
    ## 177                    Brazil  Americas 1992      67  155975974   6950.2830
    ## 178                    Brazil  Americas 1997      69  168546719   7957.9808
    ## 179                    Brazil  Americas 2002      71  179914212   8131.2128
    ## 180                    Brazil  Americas 2007      72  190010647   9065.8008
    ## 181                  Bulgaria    Europe 1952      60    7274900   2444.2866
    ## 182                  Bulgaria    Europe 1957      67    7651254   3008.6707
    ## 183                  Bulgaria    Europe 1962      70    8012946   4254.3378
    ## 184                  Bulgaria    Europe 1967      70    8310226   5577.0028
    ## 185                  Bulgaria    Europe 1972      71    8576200   6597.4944
    ## 186                  Bulgaria    Europe 1977      71    8797022   7612.2404
    ## 187                  Bulgaria    Europe 1982      71    8892098   8224.1916
    ## 188                  Bulgaria    Europe 1987      71    8971958   8239.8548
    ## 189                  Bulgaria    Europe 1992      71    8658506   6302.6234
    ## 190                  Bulgaria    Europe 1997      70    8066057   5970.3888
    ## 191                  Bulgaria    Europe 2002      72    7661799   7696.7777
    ## 192                  Bulgaria    Europe 2007      73    7322858  10680.7928
    ## 193              Burkina Faso    Africa 1952      32    4469979    543.2552
    ## 194              Burkina Faso    Africa 1957      35    4713416    617.1835
    ## 195              Burkina Faso    Africa 1962      38    4919632    722.5120
    ## 196              Burkina Faso    Africa 1967      41    5127935    794.8266
    ## 197              Burkina Faso    Africa 1972      44    5433886    854.7360
    ## 198              Burkina Faso    Africa 1977      46    5889574    743.3870
    ## 199              Burkina Faso    Africa 1982      48    6634596    807.1986
    ## 200              Burkina Faso    Africa 1987      50    7586551    912.0631
    ## 201              Burkina Faso    Africa 1992      50    8878303    931.7528
    ## 202              Burkina Faso    Africa 1997      50   10352843    946.2950
    ## 203              Burkina Faso    Africa 2002      51   12251209   1037.6452
    ## 204              Burkina Faso    Africa 2007      52   14326203   1217.0330
    ## 205                   Burundi    Africa 1952      39    2445618    339.2965
    ## 206                   Burundi    Africa 1957      41    2667518    379.5646
    ## 207                   Burundi    Africa 1962      42    2961915    355.2032
    ## 208                   Burundi    Africa 1967      44    3330989    412.9775
    ## 209                   Burundi    Africa 1972      44    3529983    464.0995
    ## 210                   Burundi    Africa 1977      46    3834415    556.1033
    ## 211                   Burundi    Africa 1982      47    4580410    559.6032
    ## 212                   Burundi    Africa 1987      48    5126023    621.8188
    ## 213                   Burundi    Africa 1992      45    5809236    631.6999
    ## 214                   Burundi    Africa 1997      45    6121610    463.1151
    ## 215                   Burundi    Africa 2002      47    7021078    446.4035
    ## 216                   Burundi    Africa 2007      50    8390505    430.0707
    ## 217                  Cambodia      Asia 1952      39    4693836    368.4693
    ## 218                  Cambodia      Asia 1957      41    5322536    434.0383
    ## 219                  Cambodia      Asia 1962      43    6083619    496.9136
    ## 220                  Cambodia      Asia 1967      45    6960067    523.4323
    ## 221                  Cambodia      Asia 1972      40    7450606    421.6240
    ## 222                  Cambodia      Asia 1977      31    6978607    524.9722
    ## 223                  Cambodia      Asia 1982      51    7272485    624.4755
    ## 224                  Cambodia      Asia 1987      54    8371791    683.8956
    ## 225                  Cambodia      Asia 1992      56   10150094    682.3032
    ## 226                  Cambodia      Asia 1997      57   11782962    734.2852
    ## 227                  Cambodia      Asia 2002      57   12926707    896.2260
    ## 228                  Cambodia      Asia 2007      60   14131858   1713.7787
    ## 229                  Cameroon    Africa 1952      39    5009067   1172.6677
    ## 230                  Cameroon    Africa 1957      40    5359923   1313.0481
    ## 231                  Cameroon    Africa 1962      43    5793633   1399.6074
    ## 232                  Cameroon    Africa 1967      45    6335506   1508.4531
    ## 233                  Cameroon    Africa 1972      47    7021028   1684.1465
    ## 234                  Cameroon    Africa 1977      49    7959865   1783.4329
    ## 235                  Cameroon    Africa 1982      53    9250831   2367.9833
    ## 236                  Cameroon    Africa 1987      55   10780667   2602.6642
    ## 237                  Cameroon    Africa 1992      54   12467171   1793.1633
    ## 238                  Cameroon    Africa 1997      52   14195809   1694.3375
    ## 239                  Cameroon    Africa 2002      50   15929988   1934.0114
    ## 240                  Cameroon    Africa 2007      50   17696293   2042.0952
    ## 241                    Canada  Americas 1952      69   14785584  11367.1611
    ## 242                    Canada  Americas 1957      70   17010154  12489.9501
    ## 243                    Canada  Americas 1962      71   18985849  13462.4855
    ## 244                    Canada  Americas 1967      72   20819767  16076.5880
    ## 245                    Canada  Americas 1972      73   22284500  18970.5709
    ## 246                    Canada  Americas 1977      74   23796400  22090.8831
    ## 247                    Canada  Americas 1982      76   25201900  22898.7921
    ## 248                    Canada  Americas 1987      77   26549700  26626.5150
    ## 249                    Canada  Americas 1992      78   28523502  26342.8843
    ## 250                    Canada  Americas 1997      79   30305843  28954.9259
    ## 251                    Canada  Americas 2002      80   31902268  33328.9651
    ## 252                    Canada  Americas 2007      81   33390141  36319.2350
    ## 253  Central African Republic    Africa 1952      35    1291695   1071.3107
    ## 254  Central African Republic    Africa 1957      37    1392284   1190.8443
    ## 255  Central African Republic    Africa 1962      39    1523478   1193.0688
    ## 256  Central African Republic    Africa 1967      41    1733638   1136.0566
    ## 257  Central African Republic    Africa 1972      43    1927260   1070.0133
    ## 258  Central African Republic    Africa 1977      47    2167533   1109.3743
    ## 259  Central African Republic    Africa 1982      48    2476971    956.7530
    ## 260  Central African Republic    Africa 1987      50    2840009    844.8764
    ## 261  Central African Republic    Africa 1992      49    3265124    747.9055
    ## 262  Central African Republic    Africa 1997      46    3696513    740.5063
    ## 263  Central African Republic    Africa 2002      43    4048013    738.6906
    ## 264  Central African Republic    Africa 2007      45    4369038    706.0165
    ## 265                      Chad    Africa 1952      38    2682462   1178.6659
    ## 266                      Chad    Africa 1957      40    2894855   1308.4956
    ## 267                      Chad    Africa 1962      42    3150417   1389.8176
    ## 268                      Chad    Africa 1967      44    3495967   1196.8106
    ## 269                      Chad    Africa 1972      46    3899068   1104.1040
    ## 270                      Chad    Africa 1977      47    4388260   1133.9850
    ## 271                      Chad    Africa 1982      50    4875118    797.9081
    ## 272                      Chad    Africa 1987      51    5498955    952.3861
    ## 273                      Chad    Africa 1992      52    6429417   1058.0643
    ## 274                      Chad    Africa 1997      52    7562011   1004.9614
    ## 275                      Chad    Africa 2002      51    8835739   1156.1819
    ## 276                      Chad    Africa 2007      51   10238807   1704.0637
    ## 277                     Chile  Americas 1952      55    6377619   3939.9788
    ## 278                     Chile  Americas 1957      56    7048426   4315.6227
    ## 279                     Chile  Americas 1962      58    7961258   4519.0943
    ## 280                     Chile  Americas 1967      61    8858908   5106.6543
    ## 281                     Chile  Americas 1972      63    9717524   5494.0244
    ## 282                     Chile  Americas 1977      67   10599793   4756.7638
    ## 283                     Chile  Americas 1982      71   11487112   5095.6657
    ## 284                     Chile  Americas 1987      72   12463354   5547.0638
    ## 285                     Chile  Americas 1992      74   13572994   7596.1260
    ## 286                     Chile  Americas 1997      76   14599929  10118.0532
    ## 287                     Chile  Americas 2002      78   15497046  10778.7838
    ## 288                     Chile  Americas 2007      79   16284741  13171.6388
    ## 289                     China      Asia 1952      44  556263527    400.4486
    ## 290                     China      Asia 1957      51  637408000    575.9870
    ## 291                     China      Asia 1962      45  665770000    487.6740
    ## 292                     China      Asia 1967      58  754550000    612.7057
    ## 293                     China      Asia 1972      63  862030000    676.9001
    ## 294                     China      Asia 1977      64  943455000    741.2375
    ## 295                     China      Asia 1982      66 1000281000    962.4214
    ## 296                     China      Asia 1987      67 1084035000   1378.9040
    ## 297                     China      Asia 1992      69 1164970000   1655.7842
    ## 298                     China      Asia 1997      70 1230075000   2289.2341
    ## 299                     China      Asia 2002      72 1280400000   3119.2809
    ## 300                     China      Asia 2007      73 1318683096   4959.1149
    ## 301                  Colombia  Americas 1952      51   12350771   2144.1151
    ## 302                  Colombia  Americas 1957      55   14485993   2323.8056
    ## 303                  Colombia  Americas 1962      58   17009885   2492.3511
    ## 304                  Colombia  Americas 1967      60   19764027   2678.7298
    ## 305                  Colombia  Americas 1972      62   22542890   3264.6600
    ## 306                  Colombia  Americas 1977      64   25094412   3815.8079
    ## 307                  Colombia  Americas 1982      67   27764644   4397.5757
    ## 308                  Colombia  Americas 1987      68   30964245   4903.2191
    ## 309                  Colombia  Americas 1992      68   34202721   5444.6486
    ## 310                  Colombia  Americas 1997      70   37657830   6117.3617
    ## 311                  Colombia  Americas 2002      72   41008227   5755.2600
    ## 312                  Colombia  Americas 2007      73   44227550   7006.5804
    ## 313                   Comoros    Africa 1952      41     153936   1102.9909
    ## 314                   Comoros    Africa 1957      42     170928   1211.1485
    ## 315                   Comoros    Africa 1962      44     191689   1406.6483
    ## 316                   Comoros    Africa 1967      46     217378   1876.0296
    ## 317                   Comoros    Africa 1972      49     250027   1937.5777
    ## 318                   Comoros    Africa 1977      51     304739   1172.6030
    ## 319                   Comoros    Africa 1982      53     348643   1267.1001
    ## 320                   Comoros    Africa 1987      55     395114   1315.9808
    ## 321                   Comoros    Africa 1992      58     454429   1246.9074
    ## 322                   Comoros    Africa 1997      61     527982   1173.6182
    ## 323                   Comoros    Africa 2002      63     614382   1075.8116
    ## 324                   Comoros    Africa 2007      65     710960    986.1479
    ## 325          Congo, Dem. Rep.    Africa 1952      39   14100005    780.5423
    ## 326          Congo, Dem. Rep.    Africa 1957      41   15577932    905.8602
    ## 327          Congo, Dem. Rep.    Africa 1962      42   17486434    896.3146
    ## 328          Congo, Dem. Rep.    Africa 1967      44   19941073    861.5932
    ## 329          Congo, Dem. Rep.    Africa 1972      46   23007669    904.8961
    ## 330          Congo, Dem. Rep.    Africa 1977      48   26480870    795.7573
    ## 331          Congo, Dem. Rep.    Africa 1982      48   30646495    673.7478
    ## 332          Congo, Dem. Rep.    Africa 1987      47   35481645    672.7748
    ## 333          Congo, Dem. Rep.    Africa 1992      46   41672143    457.7192
    ## 334          Congo, Dem. Rep.    Africa 1997      43   47798986    312.1884
    ## 335          Congo, Dem. Rep.    Africa 2002      45   55379852    241.1659
    ## 336          Congo, Dem. Rep.    Africa 2007      46   64606759    277.5519
    ## 337               Congo, Rep.    Africa 1952      42     854885   2125.6214
    ## 338               Congo, Rep.    Africa 1957      45     940458   2315.0566
    ## 339               Congo, Rep.    Africa 1962      48    1047924   2464.7832
    ## 340               Congo, Rep.    Africa 1967      52    1179760   2677.9396
    ## 341               Congo, Rep.    Africa 1972      55    1340458   3213.1527
    ## 342               Congo, Rep.    Africa 1977      56    1536769   3259.1790
    ## 343               Congo, Rep.    Africa 1982      57    1774735   4879.5075
    ## 344               Congo, Rep.    Africa 1987      57    2064095   4201.1949
    ## 345               Congo, Rep.    Africa 1992      56    2409073   4016.2395
    ## 346               Congo, Rep.    Africa 1997      53    2800947   3484.1644
    ## 347               Congo, Rep.    Africa 2002      53    3328795   3484.0620
    ## 348               Congo, Rep.    Africa 2007      55    3800610   3632.5578
    ## 349                Costa Rica  Americas 1952      57     926317   2627.0095
    ## 350                Costa Rica  Americas 1957      60    1112300   2990.0108
    ## 351                Costa Rica  Americas 1962      63    1345187   3460.9370
    ## 352                Costa Rica  Americas 1967      65    1588717   4161.7278
    ## 353                Costa Rica  Americas 1972      68    1834796   5118.1469
    ## 354                Costa Rica  Americas 1977      71    2108457   5926.8770
    ## 355                Costa Rica  Americas 1982      73    2424367   5262.7348
    ## 356                Costa Rica  Americas 1987      75    2799811   5629.9153
    ## 357                Costa Rica  Americas 1992      76    3173216   6160.4163
    ## 358                Costa Rica  Americas 1997      77    3518107   6677.0453
    ## 359                Costa Rica  Americas 2002      78    3834934   7723.4472
    ## 360                Costa Rica  Americas 2007      79    4133884   9645.0614
    ## 361             Cote d'Ivoire    Africa 1952      40    2977019   1388.5947
    ## 362             Cote d'Ivoire    Africa 1957      42    3300000   1500.8959
    ## 363             Cote d'Ivoire    Africa 1962      45    3832408   1728.8694
    ## 364             Cote d'Ivoire    Africa 1967      47    4744870   2052.0505
    ## 365             Cote d'Ivoire    Africa 1972      50    6071696   2378.2011
    ## 366             Cote d'Ivoire    Africa 1977      52    7459574   2517.7365
    ## 367             Cote d'Ivoire    Africa 1982      54    9025951   2602.7102
    ## 368             Cote d'Ivoire    Africa 1987      55   10761098   2156.9561
    ## 369             Cote d'Ivoire    Africa 1992      52   12772596   1648.0738
    ## 370             Cote d'Ivoire    Africa 1997      48   14625967   1786.2654
    ## 371             Cote d'Ivoire    Africa 2002      47   16252726   1648.8008
    ## 372             Cote d'Ivoire    Africa 2007      48   18013409   1544.7501
    ## 373                   Croatia    Europe 1952      61    3882229   3119.2365
    ## 374                   Croatia    Europe 1957      65    3991242   4338.2316
    ## 375                   Croatia    Europe 1962      67    4076557   5477.8900
    ## 376                   Croatia    Europe 1967      68    4174366   6960.2979
    ## 377                   Croatia    Europe 1972      70    4225310   9164.0901
    ## 378                   Croatia    Europe 1977      71    4318673  11305.3852
    ## 379                   Croatia    Europe 1982      70    4413368  13221.8218
    ## 380                   Croatia    Europe 1987      72    4484310  13822.5839
    ## 381                   Croatia    Europe 1992      73    4494013   8447.7949
    ## 382                   Croatia    Europe 1997      74    4444595   9875.6045
    ## 383                   Croatia    Europe 2002      75    4481020  11628.3890
    ## 384                   Croatia    Europe 2007      76    4493312  14619.2227
    ## 385                      Cuba  Americas 1952      59    6007797   5586.5388
    ## 386                      Cuba  Americas 1957      62    6640752   6092.1744
    ## 387                      Cuba  Americas 1962      65    7254373   5180.7559
    ## 388                      Cuba  Americas 1967      68    8139332   5690.2680
    ## 389                      Cuba  Americas 1972      71    8831348   5305.4453
    ## 390                      Cuba  Americas 1977      73    9537988   6380.4950
    ## 391                      Cuba  Americas 1982      74    9789224   7316.9181
    ## 392                      Cuba  Americas 1987      74   10239839   7532.9248
    ## 393                      Cuba  Americas 1992      74   10723260   5592.8440
    ## 394                      Cuba  Americas 1997      76   10983007   5431.9904
    ## 395                      Cuba  Americas 2002      77   11226999   6340.6467
    ## 396                      Cuba  Americas 2007      78   11416987   8948.1029
    ## 397            Czech Republic    Europe 1952      67    9125183   6876.1403
    ## 398            Czech Republic    Europe 1957      69    9513758   8256.3439
    ## 399            Czech Republic    Europe 1962      70    9620282  10136.8671
    ## 400            Czech Republic    Europe 1967      70    9835109  11399.4449
    ## 401            Czech Republic    Europe 1972      70    9862158  13108.4536
    ## 402            Czech Republic    Europe 1977      71   10161915  14800.1606
    ## 403            Czech Republic    Europe 1982      71   10303704  15377.2285
    ## 404            Czech Republic    Europe 1987      72   10311597  16310.4434
    ## 405            Czech Republic    Europe 1992      72   10315702  14297.0212
    ## 406            Czech Republic    Europe 1997      74   10300707  16048.5142
    ## 407            Czech Republic    Europe 2002      76   10256295  17596.2102
    ## 408            Czech Republic    Europe 2007      76   10228744  22833.3085
    ## 409                   Denmark    Europe 1952      71    4334000   9692.3852
    ## 410                   Denmark    Europe 1957      72    4487831  11099.6593
    ## 411                   Denmark    Europe 1962      72    4646899  13583.3135
    ## 412                   Denmark    Europe 1967      73    4838800  15937.2112
    ## 413                   Denmark    Europe 1972      73    4991596  18866.2072
    ## 414                   Denmark    Europe 1977      75    5088419  20422.9015
    ## 415                   Denmark    Europe 1982      75    5117810  21688.0405
    ## 416                   Denmark    Europe 1987      75    5127024  25116.1758
    ## 417                   Denmark    Europe 1992      75    5171393  26406.7399
    ## 418                   Denmark    Europe 1997      76    5283663  29804.3457
    ## 419                   Denmark    Europe 2002      77    5374693  32166.5001
    ## 420                   Denmark    Europe 2007      78    5468120  35278.4187
    ## 421                  Djibouti    Africa 1952      35      63149   2669.5295
    ## 422                  Djibouti    Africa 1957      37      71851   2864.9691
    ## 423                  Djibouti    Africa 1962      40      89898   3020.9893
    ## 424                  Djibouti    Africa 1967      42     127617   3020.0505
    ## 425                  Djibouti    Africa 1972      44     178848   3694.2124
    ## 426                  Djibouti    Africa 1977      47     228694   3081.7610
    ## 427                  Djibouti    Africa 1982      49     305991   2879.4681
    ## 428                  Djibouti    Africa 1987      50     311025   2880.1026
    ## 429                  Djibouti    Africa 1992      52     384156   2377.1562
    ## 430                  Djibouti    Africa 1997      53     417908   1895.0170
    ## 431                  Djibouti    Africa 2002      53     447416   1908.2609
    ## 432                  Djibouti    Africa 2007      55     496374   2082.4816
    ## 433        Dominican Republic  Americas 1952      46    2491346   1397.7171
    ## 434        Dominican Republic  Americas 1957      50    2923186   1544.4030
    ## 435        Dominican Republic  Americas 1962      53    3453434   1662.1374
    ## 436        Dominican Republic  Americas 1967      57    4049146   1653.7230
    ## 437        Dominican Republic  Americas 1972      60    4671329   2189.8745
    ## 438        Dominican Republic  Americas 1977      62    5302800   2681.9889
    ## 439        Dominican Republic  Americas 1982      64    5968349   2861.0924
    ## 440        Dominican Republic  Americas 1987      66    6655297   2899.8422
    ## 441        Dominican Republic  Americas 1992      68    7351181   3044.2142
    ## 442        Dominican Republic  Americas 1997      70    7992357   3614.1013
    ## 443        Dominican Republic  Americas 2002      71    8650322   4563.8082
    ## 444        Dominican Republic  Americas 2007      72    9319622   6025.3748
    ## 445                   Ecuador  Americas 1952      48    3548753   3522.1107
    ## 446                   Ecuador  Americas 1957      51    4058385   3780.5467
    ## 447                   Ecuador  Americas 1962      55    4681707   4086.1141
    ## 448                   Ecuador  Americas 1967      57    5432424   4579.0742
    ## 449                   Ecuador  Americas 1972      59    6298651   5280.9947
    ## 450                   Ecuador  Americas 1977      61    7278866   6679.6233
    ## 451                   Ecuador  Americas 1982      64    8365850   7213.7913
    ## 452                   Ecuador  Americas 1987      67    9545158   6481.7770
    ## 453                   Ecuador  Americas 1992      70   10748394   7103.7026
    ## 454                   Ecuador  Americas 1997      72   11911819   7429.4559
    ## 455                   Ecuador  Americas 2002      74   12921234   5773.0445
    ## 456                   Ecuador  Americas 2007      75   13755680   6873.2623
    ## 457                     Egypt    Africa 1952      42   22223309   1418.8224
    ## 458                     Egypt    Africa 1957      44   25009741   1458.9153
    ## 459                     Egypt    Africa 1962      47   28173309   1693.3359
    ## 460                     Egypt    Africa 1967      49   31681188   1814.8807
    ## 461                     Egypt    Africa 1972      51   34807417   2024.0081
    ## 462                     Egypt    Africa 1977      53   38783863   2785.4936
    ## 463                     Egypt    Africa 1982      56   45681811   3503.7296
    ## 464                     Egypt    Africa 1987      60   52799062   3885.4607
    ## 465                     Egypt    Africa 1992      64   59402198   3794.7552
    ## 466                     Egypt    Africa 1997      67   66134291   4173.1818
    ## 467                     Egypt    Africa 2002      70   73312559   4754.6044
    ## 468                     Egypt    Africa 2007      71   80264543   5581.1810
    ## 469               El Salvador  Americas 1952      45    2042865   3048.3029
    ## 470               El Salvador  Americas 1957      49    2355805   3421.5232
    ## 471               El Salvador  Americas 1962      52    2747687   3776.8036
    ## 472               El Salvador  Americas 1967      56    3232927   4358.5954
    ## 473               El Salvador  Americas 1972      58    3790903   4520.2460
    ## 474               El Salvador  Americas 1977      57    4282586   5138.9224
    ## 475               El Salvador  Americas 1982      57    4474873   4098.3442
    ## 476               El Salvador  Americas 1987      63    4842194   4140.4421
    ## 477               El Salvador  Americas 1992      67    5274649   4444.2317
    ## 478               El Salvador  Americas 1997      70    5783439   5154.8255
    ## 479               El Salvador  Americas 2002      71    6353681   5351.5687
    ## 480               El Salvador  Americas 2007      72    6939688   5728.3535
    ## 481         Equatorial Guinea    Africa 1952      34     216964    375.6431
    ## 482         Equatorial Guinea    Africa 1957      36     232922    426.0964
    ## 483         Equatorial Guinea    Africa 1962      37     249220    582.8420
    ## 484         Equatorial Guinea    Africa 1967      39     259864    915.5960
    ## 485         Equatorial Guinea    Africa 1972      41     277603    672.4123
    ## 486         Equatorial Guinea    Africa 1977      42     192675    958.5668
    ## 487         Equatorial Guinea    Africa 1982      44     285483    927.8253
    ## 488         Equatorial Guinea    Africa 1987      46     341244    966.8968
    ## 489         Equatorial Guinea    Africa 1992      48     387838   1132.0550
    ## 490         Equatorial Guinea    Africa 1997      48     439971   2814.4808
    ## 491         Equatorial Guinea    Africa 2002      49     495627   7703.4959
    ## 492         Equatorial Guinea    Africa 2007      52     551201  12154.0897
    ## 493                   Eritrea    Africa 1952      36    1438760    328.9406
    ## 494                   Eritrea    Africa 1957      38    1542611    344.1619
    ## 495                   Eritrea    Africa 1962      40    1666618    380.9958
    ## 496                   Eritrea    Africa 1967      42    1820319    468.7950
    ## 497                   Eritrea    Africa 1972      44    2260187    514.3242
    ## 498                   Eritrea    Africa 1977      45    2512642    505.7538
    ## 499                   Eritrea    Africa 1982      44    2637297    524.8758
    ## 500                   Eritrea    Africa 1987      46    2915959    521.1341
    ## 501                   Eritrea    Africa 1992      50    3668440    582.8585
    ## 502                   Eritrea    Africa 1997      53    4058319    913.4708
    ## 503                   Eritrea    Africa 2002      55    4414865    765.3500
    ## 504                   Eritrea    Africa 2007      58    4906585    641.3695
    ## 505                  Ethiopia    Africa 1952      34   20860941    362.1463
    ## 506                  Ethiopia    Africa 1957      37   22815614    378.9042
    ## 507                  Ethiopia    Africa 1962      40   25145372    419.4564
    ## 508                  Ethiopia    Africa 1967      42   27860297    516.1186
    ## 509                  Ethiopia    Africa 1972      44   30770372    566.2439
    ## 510                  Ethiopia    Africa 1977      45   34617799    556.8084
    ## 511                  Ethiopia    Africa 1982      45   38111756    577.8607
    ## 512                  Ethiopia    Africa 1987      47   42999530    573.7413
    ## 513                  Ethiopia    Africa 1992      48   52088559    421.3535
    ## 514                  Ethiopia    Africa 1997      49   59861301    515.8894
    ## 515                  Ethiopia    Africa 2002      51   67946797    530.0535
    ## 516                  Ethiopia    Africa 2007      53   76511887    690.8056
    ## 517                   Finland    Europe 1952      67    4090500   6424.5191
    ## 518                   Finland    Europe 1957      67    4324000   7545.4154
    ## 519                   Finland    Europe 1962      69    4491443   9371.8426
    ## 520                   Finland    Europe 1967      70    4605744  10921.6363
    ## 521                   Finland    Europe 1972      71    4639657  14358.8759
    ## 522                   Finland    Europe 1977      73    4738902  15605.4228
    ## 523                   Finland    Europe 1982      75    4826933  18533.1576
    ## 524                   Finland    Europe 1987      75    4931729  21141.0122
    ## 525                   Finland    Europe 1992      76    5041039  20647.1650
    ## 526                   Finland    Europe 1997      77    5134406  23723.9502
    ## 527                   Finland    Europe 2002      78    5193039  28204.5906
    ## 528                   Finland    Europe 2007      79    5238460  33207.0844
    ## 529                    France    Europe 1952      67   42459667   7029.8093
    ## 530                    France    Europe 1957      69   44310863   8662.8349
    ## 531                    France    Europe 1962      71   47124000  10560.4855
    ## 532                    France    Europe 1967      72   49569000  12999.9177
    ## 533                    France    Europe 1972      72   51732000  16107.1917
    ## 534                    France    Europe 1977      74   53165019  18292.6351
    ## 535                    France    Europe 1982      75   54433565  20293.8975
    ## 536                    France    Europe 1987      76   55630100  22066.4421
    ## 537                    France    Europe 1992      77   57374179  24703.7961
    ## 538                    France    Europe 1997      79   58623428  25889.7849
    ## 539                    France    Europe 2002      80   59925035  28926.0323
    ## 540                    France    Europe 2007      81   61083916  30470.0167
    ## 541                     Gabon    Africa 1952      37     420702   4293.4765
    ## 542                     Gabon    Africa 1957      39     434904   4976.1981
    ## 543                     Gabon    Africa 1962      40     455661   6631.4592
    ## 544                     Gabon    Africa 1967      45     489004   8358.7620
    ## 545                     Gabon    Africa 1972      49     537977  11401.9484
    ## 546                     Gabon    Africa 1977      53     706367  21745.5733
    ## 547                     Gabon    Africa 1982      57     753874  15113.3619
    ## 548                     Gabon    Africa 1987      60     880397  11864.4084
    ## 549                     Gabon    Africa 1992      61     985739  13522.1575
    ## 550                     Gabon    Africa 1997      60    1126189  14722.8419
    ## 551                     Gabon    Africa 2002      57    1299304  12521.7139
    ## 552                     Gabon    Africa 2007      57    1454867  13206.4845
    ## 553                    Gambia    Africa 1952      30     284320    485.2307
    ## 554                    Gambia    Africa 1957      32     323150    520.9267
    ## 555                    Gambia    Africa 1962      34     374020    599.6503
    ## 556                    Gambia    Africa 1967      36     439593    734.7829
    ## 557                    Gambia    Africa 1972      38     517101    756.0868
    ## 558                    Gambia    Africa 1977      42     608274    884.7553
    ## 559                    Gambia    Africa 1982      46     715523    835.8096
    ## 560                    Gambia    Africa 1987      49     848406    611.6589
    ## 561                    Gambia    Africa 1992      53    1025384    665.6244
    ## 562                    Gambia    Africa 1997      56    1235767    653.7302
    ## 563                    Gambia    Africa 2002      58    1457766    660.5856
    ## 564                    Gambia    Africa 2007      59    1688359    752.7497
    ## 565                   Germany    Europe 1952      68   69145952   7144.1144
    ## 566                   Germany    Europe 1957      69   71019069  10187.8267
    ## 567                   Germany    Europe 1962      70   73739117  12902.4629
    ## 568                   Germany    Europe 1967      71   76368453  14745.6256
    ## 569                   Germany    Europe 1972      71   78717088  18016.1803
    ## 570                   Germany    Europe 1977      72   78160773  20512.9212
    ## 571                   Germany    Europe 1982      74   78335266  22031.5327
    ## 572                   Germany    Europe 1987      75   77718298  24639.1857
    ## 573                   Germany    Europe 1992      76   80597764  26505.3032
    ## 574                   Germany    Europe 1997      77   82011073  27788.8842
    ## 575                   Germany    Europe 2002      79   82350671  30035.8020
    ## 576                   Germany    Europe 2007      79   82400996  32170.3744
    ## 577                     Ghana    Africa 1952      43    5581001    911.2989
    ## 578                     Ghana    Africa 1957      45    6391288   1043.5615
    ## 579                     Ghana    Africa 1962      46    7355248   1190.0411
    ## 580                     Ghana    Africa 1967      48    8490213   1125.6972
    ## 581                     Ghana    Africa 1972      50    9354120   1178.2237
    ## 582                     Ghana    Africa 1977      52   10538093    993.2240
    ## 583                     Ghana    Africa 1982      54   11400338    876.0326
    ## 584                     Ghana    Africa 1987      56   14168101    847.0061
    ## 585                     Ghana    Africa 1992      58   16278738    925.0602
    ## 586                     Ghana    Africa 1997      59   18418288   1005.2458
    ## 587                     Ghana    Africa 2002      58   20550751   1111.9846
    ## 588                     Ghana    Africa 2007      60   22873338   1327.6089
    ## 589                    Greece    Europe 1952      66    7733250   3530.6901
    ## 590                    Greece    Europe 1957      68    8096218   4916.2999
    ## 591                    Greece    Europe 1962      70    8448233   6017.1907
    ## 592                    Greece    Europe 1967      71    8716441   8513.0970
    ## 593                    Greece    Europe 1972      72    8888628  12724.8296
    ## 594                    Greece    Europe 1977      74    9308479  14195.5243
    ## 595                    Greece    Europe 1982      75    9786480  15268.4209
    ## 596                    Greece    Europe 1987      77    9974490  16120.5284
    ## 597                    Greece    Europe 1992      77   10325429  17541.4963
    ## 598                    Greece    Europe 1997      78   10502372  18747.6981
    ## 599                    Greece    Europe 2002      78   10603863  22514.2548
    ## 600                    Greece    Europe 2007      79   10706290  27538.4119
    ## 601                 Guatemala  Americas 1952      42    3146381   2428.2378
    ## 602                 Guatemala  Americas 1957      44    3640876   2617.1560
    ## 603                 Guatemala  Americas 1962      47    4208858   2750.3644
    ## 604                 Guatemala  Americas 1967      50    4690773   3242.5311
    ## 605                 Guatemala  Americas 1972      54    5149581   4031.4083
    ## 606                 Guatemala  Americas 1977      56    5703430   4879.9927
    ## 607                 Guatemala  Americas 1982      58    6395630   4820.4948
    ## 608                 Guatemala  Americas 1987      61    7326406   4246.4860
    ## 609                 Guatemala  Americas 1992      63    8486949   4439.4508
    ## 610                 Guatemala  Americas 1997      66    9803875   4684.3138
    ## 611                 Guatemala  Americas 2002      69   11178650   4858.3475
    ## 612                 Guatemala  Americas 2007      70   12572928   5186.0500
    ## 613                    Guinea    Africa 1952      34    2664249    510.1965
    ## 614                    Guinea    Africa 1957      35    2876726    576.2670
    ## 615                    Guinea    Africa 1962      36    3140003    686.3737
    ## 616                    Guinea    Africa 1967      37    3451418    708.7595
    ## 617                    Guinea    Africa 1972      39    3811387    741.6662
    ## 618                    Guinea    Africa 1977      41    4227026    874.6859
    ## 619                    Guinea    Africa 1982      43    4710497    857.2504
    ## 620                    Guinea    Africa 1987      46    5650262    805.5725
    ## 621                    Guinea    Africa 1992      49    6990574    794.3484
    ## 622                    Guinea    Africa 1997      51    8048834    869.4498
    ## 623                    Guinea    Africa 2002      54    8807818    945.5836
    ## 624                    Guinea    Africa 2007      56    9947814    942.6542
    ## 625             Guinea-Bissau    Africa 1952      32     580653    299.8503
    ## 626             Guinea-Bissau    Africa 1957      33     601095    431.7905
    ## 627             Guinea-Bissau    Africa 1962      34     627820    522.0344
    ## 628             Guinea-Bissau    Africa 1967      35     601287    715.5806
    ## 629             Guinea-Bissau    Africa 1972      36     625361    820.2246
    ## 630             Guinea-Bissau    Africa 1977      37     745228    764.7260
    ## 631             Guinea-Bissau    Africa 1982      39     825987    838.1240
    ## 632             Guinea-Bissau    Africa 1987      41     927524    736.4154
    ## 633             Guinea-Bissau    Africa 1992      43    1050938    745.5399
    ## 634             Guinea-Bissau    Africa 1997      45    1193708    796.6645
    ## 635             Guinea-Bissau    Africa 2002      46    1332459    575.7047
    ## 636             Guinea-Bissau    Africa 2007      46    1472041    579.2317
    ## 637                     Haiti  Americas 1952      38    3201488   1840.3669
    ## 638                     Haiti  Americas 1957      41    3507701   1726.8879
    ## 639                     Haiti  Americas 1962      44    3880130   1796.5890
    ## 640                     Haiti  Americas 1967      46    4318137   1452.0577
    ## 641                     Haiti  Americas 1972      48    4698301   1654.4569
    ## 642                     Haiti  Americas 1977      50    4908554   1874.2989
    ## 643                     Haiti  Americas 1982      51    5198399   2011.1595
    ## 644                     Haiti  Americas 1987      54    5756203   1823.0160
    ## 645                     Haiti  Americas 1992      55    6326682   1456.3095
    ## 646                     Haiti  Americas 1997      57    6913545   1341.7269
    ## 647                     Haiti  Americas 2002      58    7607651   1270.3649
    ## 648                     Haiti  Americas 2007      61    8502814   1201.6372
    ## 649                  Honduras  Americas 1952      42    1517453   2194.9262
    ## 650                  Honduras  Americas 1957      45    1770390   2220.4877
    ## 651                  Honduras  Americas 1962      48    2090162   2291.1568
    ## 652                  Honduras  Americas 1967      51    2500689   2538.2694
    ## 653                  Honduras  Americas 1972      54    2965146   2529.8423
    ## 654                  Honduras  Americas 1977      57    3055235   3203.2081
    ## 655                  Honduras  Americas 1982      61    3669448   3121.7608
    ## 656                  Honduras  Americas 1987      64    4372203   3023.0967
    ## 657                  Honduras  Americas 1992      66    5077347   3081.6946
    ## 658                  Honduras  Americas 1997      68    5867957   3160.4549
    ## 659                  Honduras  Americas 2002      69    6677328   3099.7287
    ## 660                  Honduras  Americas 2007      70    7483763   3548.3308
    ## 661          Hong Kong, China      Asia 1952      61    2125900   3054.4212
    ## 662          Hong Kong, China      Asia 1957      65    2736300   3629.0765
    ## 663          Hong Kong, China      Asia 1962      68    3305200   4692.6483
    ## 664          Hong Kong, China      Asia 1967      70    3722800   6197.9628
    ## 665          Hong Kong, China      Asia 1972      72    4115700   8315.9281
    ## 666          Hong Kong, China      Asia 1977      74    4583700  11186.1413
    ## 667          Hong Kong, China      Asia 1982      75    5264500  14560.5305
    ## 668          Hong Kong, China      Asia 1987      76    5584510  20038.4727
    ## 669          Hong Kong, China      Asia 1992      78    5829696  24757.6030
    ## 670          Hong Kong, China      Asia 1997      80    6495918  28377.6322
    ## 671          Hong Kong, China      Asia 2002      81    6762476  30209.0152
    ## 672          Hong Kong, China      Asia 2007      82    6980412  39724.9787
    ## 673                   Hungary    Europe 1952      64    9504000   5263.6738
    ## 674                   Hungary    Europe 1957      66    9839000   6040.1800
    ## 675                   Hungary    Europe 1962      68   10063000   7550.3599
    ## 676                   Hungary    Europe 1967      70   10223422   9326.6447
    ## 677                   Hungary    Europe 1972      70   10394091  10168.6561
    ## 678                   Hungary    Europe 1977      70   10637171  11674.8374
    ## 679                   Hungary    Europe 1982      69   10705535  12545.9907
    ## 680                   Hungary    Europe 1987      70   10612740  12986.4800
    ## 681                   Hungary    Europe 1992      69   10348684  10535.6285
    ## 682                   Hungary    Europe 1997      71   10244684  11712.7768
    ## 683                   Hungary    Europe 2002      73   10083313  14843.9356
    ## 684                   Hungary    Europe 2007      73    9956108  18008.9444
    ## 685                   Iceland    Europe 1952      72     147962   7267.6884
    ## 686                   Iceland    Europe 1957      73     165110   9244.0014
    ## 687                   Iceland    Europe 1962      74     182053  10350.1591
    ## 688                   Iceland    Europe 1967      74     198676  13319.8957
    ## 689                   Iceland    Europe 1972      74     209275  15798.0636
    ## 690                   Iceland    Europe 1977      76     221823  19654.9625
    ## 691                   Iceland    Europe 1982      77     233997  23269.6075
    ## 692                   Iceland    Europe 1987      77     244676  26923.2063
    ## 693                   Iceland    Europe 1992      79     259012  25144.3920
    ## 694                   Iceland    Europe 1997      79     271192  28061.0997
    ## 695                   Iceland    Europe 2002      80     288030  31163.2020
    ## 696                   Iceland    Europe 2007      82     301931  36180.7892
    ## 697                     India      Asia 1952      37  372000000    546.5657
    ## 698                     India      Asia 1957      40  409000000    590.0620
    ## 699                     India      Asia 1962      44  454000000    658.3472
    ## 700                     India      Asia 1967      47  506000000    700.7706
    ## 701                     India      Asia 1972      51  567000000    724.0325
    ## 702                     India      Asia 1977      54  634000000    813.3373
    ## 703                     India      Asia 1982      57  708000000    855.7235
    ## 704                     India      Asia 1987      59  788000000    976.5127
    ## 705                     India      Asia 1992      60  872000000   1164.4068
    ## 706                     India      Asia 1997      62  959000000   1458.8174
    ## 707                     India      Asia 2002      63 1034172547   1746.7695
    ## 708                     India      Asia 2007      65 1110396331   2452.2104
    ## 709                 Indonesia      Asia 1952      37   82052000    749.6817
    ## 710                 Indonesia      Asia 1957      40   90124000    858.9003
    ## 711                 Indonesia      Asia 1962      43   99028000    849.2898
    ## 712                 Indonesia      Asia 1967      46  109343000    762.4318
    ## 713                 Indonesia      Asia 1972      49  121282000   1111.1079
    ## 714                 Indonesia      Asia 1977      53  136725000   1382.7021
    ## 715                 Indonesia      Asia 1982      56  153343000   1516.8730
    ## 716                 Indonesia      Asia 1987      60  169276000   1748.3570
    ## 717                 Indonesia      Asia 1992      63  184816000   2383.1409
    ## 718                 Indonesia      Asia 1997      66  199278000   3119.3356
    ## 719                 Indonesia      Asia 2002      69  211060000   2873.9129
    ## 720                 Indonesia      Asia 2007      71  223547000   3540.6516
    ## 721                      Iran      Asia 1952      45   17272000   3035.3260
    ## 722                      Iran      Asia 1957      47   19792000   3290.2576
    ## 723                      Iran      Asia 1962      49   22874000   4187.3298
    ## 724                      Iran      Asia 1967      52   26538000   5906.7318
    ## 725                      Iran      Asia 1972      55   30614000   9613.8186
    ## 726                      Iran      Asia 1977      58   35480679  11888.5951
    ## 727                      Iran      Asia 1982      60   43072751   7608.3346
    ## 728                      Iran      Asia 1987      63   51889696   6642.8814
    ## 729                      Iran      Asia 1992      66   60397973   7235.6532
    ## 730                      Iran      Asia 1997      68   63327987   8263.5903
    ## 731                      Iran      Asia 2002      69   66907826   9240.7620
    ## 732                      Iran      Asia 2007      71   69453570  11605.7145
    ## 733                      Iraq      Asia 1952      45    5441766   4129.7661
    ## 734                      Iraq      Asia 1957      48    6248643   6229.3336
    ## 735                      Iraq      Asia 1962      51    7240260   8341.7378
    ## 736                      Iraq      Asia 1967      54    8519282   8931.4598
    ## 737                      Iraq      Asia 1972      57   10061506   9576.0376
    ## 738                      Iraq      Asia 1977      60   11882916  14688.2351
    ## 739                      Iraq      Asia 1982      62   14173318  14517.9071
    ## 740                      Iraq      Asia 1987      65   16543189  11643.5727
    ## 741                      Iraq      Asia 1992      59   17861905   3745.6407
    ## 742                      Iraq      Asia 1997      59   20775703   3076.2398
    ## 743                      Iraq      Asia 2002      57   24001816   4390.7173
    ## 744                      Iraq      Asia 2007      60   27499638   4471.0619
    ## 745                   Ireland    Europe 1952      67    2952156   5210.2803
    ## 746                   Ireland    Europe 1957      69    2878220   5599.0779
    ## 747                   Ireland    Europe 1962      70    2830000   6631.5973
    ## 748                   Ireland    Europe 1967      71    2900100   7655.5690
    ## 749                   Ireland    Europe 1972      71    3024400   9530.7729
    ## 750                   Ireland    Europe 1977      72    3271900  11150.9811
    ## 751                   Ireland    Europe 1982      73    3480000  12618.3214
    ## 752                   Ireland    Europe 1987      74    3539900  13872.8665
    ## 753                   Ireland    Europe 1992      75    3557761  17558.8155
    ## 754                   Ireland    Europe 1997      76    3667233  24521.9471
    ## 755                   Ireland    Europe 2002      78    3879155  34077.0494
    ## 756                   Ireland    Europe 2007      79    4109086  40675.9964
    ## 757                    Israel      Asia 1952      65    1620914   4086.5221
    ## 758                    Israel      Asia 1957      68    1944401   5385.2785
    ## 759                    Israel      Asia 1962      69    2310904   7105.6307
    ## 760                    Israel      Asia 1967      71    2693585   8393.7414
    ## 761                    Israel      Asia 1972      72    3095893  12786.9322
    ## 762                    Israel      Asia 1977      73    3495918  13306.6192
    ## 763                    Israel      Asia 1982      74    3858421  15367.0292
    ## 764                    Israel      Asia 1987      76    4203148  17122.4799
    ## 765                    Israel      Asia 1992      77    4936550  18051.5225
    ## 766                    Israel      Asia 1997      78    5531387  20896.6092
    ## 767                    Israel      Asia 2002      80    6029529  21905.5951
    ## 768                    Israel      Asia 2007      81    6426679  25523.2771
    ## 769                     Italy    Europe 1952      66   47666000   4931.4042
    ## 770                     Italy    Europe 1957      68   49182000   6248.6562
    ## 771                     Italy    Europe 1962      69   50843200   8243.5823
    ## 772                     Italy    Europe 1967      71   52667100  10022.4013
    ## 773                     Italy    Europe 1972      72   54365564  12269.2738
    ## 774                     Italy    Europe 1977      73   56059245  14255.9847
    ## 775                     Italy    Europe 1982      75   56535636  16537.4835
    ## 776                     Italy    Europe 1987      76   56729703  19207.2348
    ## 777                     Italy    Europe 1992      77   56840847  22013.6449
    ## 778                     Italy    Europe 1997      79   57479469  24675.0245
    ## 779                     Italy    Europe 2002      80   57926999  27968.0982
    ## 780                     Italy    Europe 2007      81   58147733  28569.7197
    ## 781                   Jamaica  Americas 1952      59    1426095   2898.5309
    ## 782                   Jamaica  Americas 1957      63    1535090   4756.5258
    ## 783                   Jamaica  Americas 1962      66    1665128   5246.1075
    ## 784                   Jamaica  Americas 1967      68    1861096   6124.7035
    ## 785                   Jamaica  Americas 1972      69    1997616   7433.8893
    ## 786                   Jamaica  Americas 1977      70    2156814   6650.1956
    ## 787                   Jamaica  Americas 1982      71    2298309   6068.0513
    ## 788                   Jamaica  Americas 1987      72    2326606   6351.2375
    ## 789                   Jamaica  Americas 1992      72    2378618   7404.9237
    ## 790                   Jamaica  Americas 1997      72    2531311   7121.9247
    ## 791                   Jamaica  Americas 2002      72    2664659   6994.7749
    ## 792                   Jamaica  Americas 2007      73    2780132   7320.8803
    ## 793                     Japan      Asia 1952      63   86459025   3216.9563
    ## 794                     Japan      Asia 1957      66   91563009   4317.6944
    ## 795                     Japan      Asia 1962      69   95831757   6576.6495
    ## 796                     Japan      Asia 1967      71  100825279   9847.7886
    ## 797                     Japan      Asia 1972      73  107188273  14778.7864
    ## 798                     Japan      Asia 1977      75  113872473  16610.3770
    ## 799                     Japan      Asia 1982      77  118454974  19384.1057
    ## 800                     Japan      Asia 1987      79  122091325  22375.9419
    ## 801                     Japan      Asia 1992      79  124329269  26824.8951
    ## 802                     Japan      Asia 1997      81  125956499  28816.5850
    ## 803                     Japan      Asia 2002      82  127065841  28604.5919
    ## 804                     Japan      Asia 2007      83  127467972  31656.0681
    ## 805                    Jordan      Asia 1952      43     607914   1546.9078
    ## 806                    Jordan      Asia 1957      46     746559   1886.0806
    ## 807                    Jordan      Asia 1962      48     933559   2348.0092
    ## 808                    Jordan      Asia 1967      52    1255058   2741.7963
    ## 809                    Jordan      Asia 1972      57    1613551   2110.8563
    ## 810                    Jordan      Asia 1977      61    1937652   2852.3516
    ## 811                    Jordan      Asia 1982      64    2347031   4161.4160
    ## 812                    Jordan      Asia 1987      66    2820042   4448.6799
    ## 813                    Jordan      Asia 1992      68    3867409   3431.5936
    ## 814                    Jordan      Asia 1997      70    4526235   3645.3796
    ## 815                    Jordan      Asia 2002      71    5307470   3844.9172
    ## 816                    Jordan      Asia 2007      73    6053193   4519.4612
    ## 817                     Kenya    Africa 1952      42    6464046    853.5409
    ## 818                     Kenya    Africa 1957      45    7454779    944.4383
    ## 819                     Kenya    Africa 1962      48    8678557    896.9664
    ## 820                     Kenya    Africa 1967      51   10191512   1056.7365
    ## 821                     Kenya    Africa 1972      54   12044785   1222.3600
    ## 822                     Kenya    Africa 1977      56   14500404   1267.6132
    ## 823                     Kenya    Africa 1982      59   17661452   1348.2258
    ## 824                     Kenya    Africa 1987      59   21198082   1361.9369
    ## 825                     Kenya    Africa 1992      59   25020539   1341.9217
    ## 826                     Kenya    Africa 1997      54   28263827   1360.4850
    ## 827                     Kenya    Africa 2002      51   31386842   1287.5147
    ## 828                     Kenya    Africa 2007      54   35610177   1463.2493
    ## 829          Korea, Dem. Rep.      Asia 1952      50    8865488   1088.2778
    ## 830          Korea, Dem. Rep.      Asia 1957      54    9411381   1571.1347
    ## 831          Korea, Dem. Rep.      Asia 1962      57   10917494   1621.6936
    ## 832          Korea, Dem. Rep.      Asia 1967      60   12617009   2143.5406
    ## 833          Korea, Dem. Rep.      Asia 1972      64   14781241   3701.6215
    ## 834          Korea, Dem. Rep.      Asia 1977      67   16325320   4106.3012
    ## 835          Korea, Dem. Rep.      Asia 1982      69   17647518   4106.5253
    ## 836          Korea, Dem. Rep.      Asia 1987      71   19067554   4106.4923
    ## 837          Korea, Dem. Rep.      Asia 1992      70   20711375   3726.0635
    ## 838          Korea, Dem. Rep.      Asia 1997      68   21585105   1690.7568
    ## 839          Korea, Dem. Rep.      Asia 2002      67   22215365   1646.7582
    ## 840          Korea, Dem. Rep.      Asia 2007      67   23301725   1593.0655
    ## 841               Korea, Rep.      Asia 1952      47   20947571   1030.5922
    ## 842               Korea, Rep.      Asia 1957      53   22611552   1487.5935
    ## 843               Korea, Rep.      Asia 1962      55   26420307   1536.3444
    ## 844               Korea, Rep.      Asia 1967      58   30131000   2029.2281
    ## 845               Korea, Rep.      Asia 1972      63   33505000   3030.8767
    ## 846               Korea, Rep.      Asia 1977      65   36436000   4657.2210
    ## 847               Korea, Rep.      Asia 1982      67   39326000   5622.9425
    ## 848               Korea, Rep.      Asia 1987      70   41622000   8533.0888
    ## 849               Korea, Rep.      Asia 1992      72   43805450  12104.2787
    ## 850               Korea, Rep.      Asia 1997      75   46173816  15993.5280
    ## 851               Korea, Rep.      Asia 2002      77   47969150  19233.9882
    ## 852               Korea, Rep.      Asia 2007      79   49044790  23348.1397
    ## 853                    Kuwait      Asia 1952      56     160000 108382.3529
    ## 854                    Kuwait      Asia 1957      58     212846 113523.1329
    ## 855                    Kuwait      Asia 1962      60     358266  95458.1118
    ## 856                    Kuwait      Asia 1967      65     575003  80894.8833
    ## 857                    Kuwait      Asia 1972      68     841934 109347.8670
    ## 858                    Kuwait      Asia 1977      69    1140357  59265.4771
    ## 859                    Kuwait      Asia 1982      71    1497494  31354.0357
    ## 860                    Kuwait      Asia 1987      74    1891487  28118.4300
    ## 861                    Kuwait      Asia 1992      75    1418095  34932.9196
    ## 862                    Kuwait      Asia 1997      76    1765345  40300.6200
    ## 863                    Kuwait      Asia 2002      77    2111561  35110.1057
    ## 864                    Kuwait      Asia 2007      78    2505559  47306.9898
    ## 865                   Lebanon      Asia 1952      56    1439529   4834.8041
    ## 866                   Lebanon      Asia 1957      59    1647412   6089.7869
    ## 867                   Lebanon      Asia 1962      62    1886848   5714.5606
    ## 868                   Lebanon      Asia 1967      64    2186894   6006.9830
    ## 869                   Lebanon      Asia 1972      65    2680018   7486.3843
    ## 870                   Lebanon      Asia 1977      66    3115787   8659.6968
    ## 871                   Lebanon      Asia 1982      67    3086876   7640.5195
    ## 872                   Lebanon      Asia 1987      68    3089353   5377.0913
    ## 873                   Lebanon      Asia 1992      69    3219994   6890.8069
    ## 874                   Lebanon      Asia 1997      70    3430388   8754.9639
    ## 875                   Lebanon      Asia 2002      71    3677780   9313.9388
    ## 876                   Lebanon      Asia 2007      72    3921278  10461.0587
    ## 877                   Lesotho    Africa 1952      42     748747    298.8462
    ## 878                   Lesotho    Africa 1957      45     813338    335.9971
    ## 879                   Lesotho    Africa 1962      48     893143    411.8006
    ## 880                   Lesotho    Africa 1967      48     996380    498.6390
    ## 881                   Lesotho    Africa 1972      50    1116779    496.5816
    ## 882                   Lesotho    Africa 1977      52    1251524    745.3695
    ## 883                   Lesotho    Africa 1982      55    1411807    797.2631
    ## 884                   Lesotho    Africa 1987      57    1599200    773.9932
    ## 885                   Lesotho    Africa 1992      60    1803195    977.4863
    ## 886                   Lesotho    Africa 1997      56    1982823   1186.1480
    ## 887                   Lesotho    Africa 2002      45    2046772   1275.1846
    ## 888                   Lesotho    Africa 2007      43    2012649   1569.3314
    ## 889                   Liberia    Africa 1952      38     863308    575.5730
    ## 890                   Liberia    Africa 1957      39     975950    620.9700
    ## 891                   Liberia    Africa 1962      41    1112796    634.1952
    ## 892                   Liberia    Africa 1967      42    1279406    713.6036
    ## 893                   Liberia    Africa 1972      43    1482628    803.0055
    ## 894                   Liberia    Africa 1977      44    1703617    640.3224
    ## 895                   Liberia    Africa 1982      45    1956875    572.1996
    ## 896                   Liberia    Africa 1987      46    2269414    506.1139
    ## 897                   Liberia    Africa 1992      41    1912974    636.6229
    ## 898                   Liberia    Africa 1997      42    2200725    609.1740
    ## 899                   Liberia    Africa 2002      44    2814651    531.4824
    ## 900                   Liberia    Africa 2007      46    3193942    414.5073
    ## 901                     Libya    Africa 1952      43    1019729   2387.5481
    ## 902                     Libya    Africa 1957      45    1201578   3448.2844
    ## 903                     Libya    Africa 1962      48    1441863   6757.0308
    ## 904                     Libya    Africa 1967      50    1759224  18772.7517
    ## 905                     Libya    Africa 1972      53    2183877  21011.4972
    ## 906                     Libya    Africa 1977      57    2721783  21951.2118
    ## 907                     Libya    Africa 1982      62    3344074  17364.2754
    ## 908                     Libya    Africa 1987      66    3799845  11770.5898
    ## 909                     Libya    Africa 1992      69    4364501   9640.1385
    ## 910                     Libya    Africa 1997      72    4759670   9467.4461
    ## 911                     Libya    Africa 2002      73    5368585   9534.6775
    ## 912                     Libya    Africa 2007      74    6036914  12057.4993
    ## 913                Madagascar    Africa 1952      37    4762912   1443.0117
    ## 914                Madagascar    Africa 1957      39    5181679   1589.2027
    ## 915                Madagascar    Africa 1962      41    5703324   1643.3871
    ## 916                Madagascar    Africa 1967      43    6334556   1634.0473
    ## 917                Madagascar    Africa 1972      45    7082430   1748.5630
    ## 918                Madagascar    Africa 1977      47    8007166   1544.2286
    ## 919                Madagascar    Africa 1982      49    9171477   1302.8787
    ## 920                Madagascar    Africa 1987      49   10568642   1155.4419
    ## 921                Madagascar    Africa 1992      52   12210395   1040.6762
    ## 922                Madagascar    Africa 1997      55   14165114    986.2959
    ## 923                Madagascar    Africa 2002      57   16473477    894.6371
    ## 924                Madagascar    Africa 2007      59   19167654   1044.7701
    ## 925                    Malawi    Africa 1952      36    2917802    369.1651
    ## 926                    Malawi    Africa 1957      37    3221238    416.3698
    ## 927                    Malawi    Africa 1962      38    3628608    427.9011
    ## 928                    Malawi    Africa 1967      39    4147252    495.5148
    ## 929                    Malawi    Africa 1972      42    4730997    584.6220
    ## 930                    Malawi    Africa 1977      44    5637246    663.2237
    ## 931                    Malawi    Africa 1982      46    6502825    632.8039
    ## 932                    Malawi    Africa 1987      47    7824747    635.5174
    ## 933                    Malawi    Africa 1992      49   10014249    563.2000
    ## 934                    Malawi    Africa 1997      47   10419991    692.2758
    ## 935                    Malawi    Africa 2002      45   11824495    665.4231
    ## 936                    Malawi    Africa 2007      48   13327079    759.3499
    ## 937                  Malaysia      Asia 1952      48    6748378   1831.1329
    ## 938                  Malaysia      Asia 1957      52    7739235   1810.0670
    ## 939                  Malaysia      Asia 1962      56    8906385   2036.8849
    ## 940                  Malaysia      Asia 1967      59   10154878   2277.7424
    ## 941                  Malaysia      Asia 1972      63   11441462   2849.0948
    ## 942                  Malaysia      Asia 1977      65   12845381   3827.9216
    ## 943                  Malaysia      Asia 1982      68   14441916   4920.3560
    ## 944                  Malaysia      Asia 1987      70   16331785   5249.8027
    ## 945                  Malaysia      Asia 1992      71   18319502   7277.9128
    ## 946                  Malaysia      Asia 1997      72   20476091  10132.9096
    ## 947                  Malaysia      Asia 2002      73   22662365  10206.9779
    ## 948                  Malaysia      Asia 2007      74   24821286  12451.6558
    ## 949                      Mali    Africa 1952      34    3838168    452.3370
    ## 950                      Mali    Africa 1957      35    4241884    490.3822
    ## 951                      Mali    Africa 1962      37    4690372    496.1743
    ## 952                      Mali    Africa 1967      38    5212416    545.0099
    ## 953                      Mali    Africa 1972      40    5828158    581.3689
    ## 954                      Mali    Africa 1977      42    6491649    686.3953
    ## 955                      Mali    Africa 1982      44    6998256    618.0141
    ## 956                      Mali    Africa 1987      46    7634008    684.1716
    ## 957                      Mali    Africa 1992      48    8416215    739.0144
    ## 958                      Mali    Africa 1997      50    9384984    790.2580
    ## 959                      Mali    Africa 2002      52   10580176    951.4098
    ## 960                      Mali    Africa 2007      54   12031795   1042.5816
    ## 961                Mauritania    Africa 1952      41    1022556    743.1159
    ## 962                Mauritania    Africa 1957      42    1076852    846.1203
    ## 963                Mauritania    Africa 1962      44    1146757   1055.8960
    ## 964                Mauritania    Africa 1967      46    1230542   1421.1452
    ## 965                Mauritania    Africa 1972      48    1332786   1586.8518
    ## 966                Mauritania    Africa 1977      51    1456688   1497.4922
    ## 967                Mauritania    Africa 1982      54    1622136   1481.1502
    ## 968                Mauritania    Africa 1987      56    1841240   1421.6036
    ## 969                Mauritania    Africa 1992      58    2119465   1361.3698
    ## 970                Mauritania    Africa 1997      60    2444741   1483.1361
    ## 971                Mauritania    Africa 2002      62    2828858   1579.0195
    ## 972                Mauritania    Africa 2007      64    3270065   1803.1515
    ## 973                 Mauritius    Africa 1952      51     516556   1967.9557
    ## 974                 Mauritius    Africa 1957      58     609816   2034.0380
    ## 975                 Mauritius    Africa 1962      60     701016   2529.0675
    ## 976                 Mauritius    Africa 1967      62     789309   2475.3876
    ## 977                 Mauritius    Africa 1972      63     851334   2575.4842
    ## 978                 Mauritius    Africa 1977      65     913025   3710.9830
    ## 979                 Mauritius    Africa 1982      67     992040   3688.0377
    ## 980                 Mauritius    Africa 1987      69    1042663   4783.5869
    ## 981                 Mauritius    Africa 1992      70    1096202   6058.2538
    ## 982                 Mauritius    Africa 1997      71    1149818   7425.7053
    ## 983                 Mauritius    Africa 2002      72    1200206   9021.8159
    ## 984                 Mauritius    Africa 2007      73    1250882  10956.9911
    ## 985                    Mexico  Americas 1952      51   30144317   3478.1255
    ## 986                    Mexico  Americas 1957      55   35015548   4131.5466
    ## 987                    Mexico  Americas 1962      58   41121485   4581.6094
    ## 988                    Mexico  Americas 1967      60   47995559   5754.7339
    ## 989                    Mexico  Americas 1972      62   55984294   6809.4067
    ## 990                    Mexico  Americas 1977      65   63759976   7674.9291
    ## 991                    Mexico  Americas 1982      67   71640904   9611.1475
    ## 992                    Mexico  Americas 1987      69   80122492   8688.1560
    ## 993                    Mexico  Americas 1992      71   88111030   9472.3843
    ## 994                    Mexico  Americas 1997      74   95895146   9767.2975
    ## 995                    Mexico  Americas 2002      75  102479927  10742.4405
    ## 996                    Mexico  Americas 2007      76  108700891  11977.5750
    ## 997                  Mongolia      Asia 1952      42     800663    786.5669
    ## 998                  Mongolia      Asia 1957      45     882134    912.6626
    ## 999                  Mongolia      Asia 1962      48    1010280   1056.3540
    ## 1000                 Mongolia      Asia 1967      51    1149500   1226.0411
    ## 1001                 Mongolia      Asia 1972      54    1320500   1421.7420
    ## 1002                 Mongolia      Asia 1977      55    1528000   1647.5117
    ## 1003                 Mongolia      Asia 1982      57    1756032   2000.6031
    ## 1004                 Mongolia      Asia 1987      60    2015133   2338.0083
    ## 1005                 Mongolia      Asia 1992      61    2312802   1785.4020
    ## 1006                 Mongolia      Asia 1997      64    2494803   1902.2521
    ## 1007                 Mongolia      Asia 2002      65    2674234   2140.7393
    ## 1008                 Mongolia      Asia 2007      67    2874127   3095.7723
    ## 1009               Montenegro    Europe 1952      59     413834   2647.5856
    ## 1010               Montenegro    Europe 1957      61     442829   3682.2599
    ## 1011               Montenegro    Europe 1962      64     474528   4649.5938
    ## 1012               Montenegro    Europe 1967      67     501035   5907.8509
    ## 1013               Montenegro    Europe 1972      71     527678   7778.4140
    ## 1014               Montenegro    Europe 1977      73     560073   9595.9299
    ## 1015               Montenegro    Europe 1982      74     562548  11222.5876
    ## 1016               Montenegro    Europe 1987      75     569473  11732.5102
    ## 1017               Montenegro    Europe 1992      75     621621   7003.3390
    ## 1018               Montenegro    Europe 1997      75     692651   6465.6133
    ## 1019               Montenegro    Europe 2002      74     720230   6557.1943
    ## 1020               Montenegro    Europe 2007      75     684736   9253.8961
    ## 1021                  Morocco    Africa 1952      43    9939217   1688.2036
    ## 1022                  Morocco    Africa 1957      45   11406350   1642.0023
    ## 1023                  Morocco    Africa 1962      48   13056604   1566.3535
    ## 1024                  Morocco    Africa 1967      50   14770296   1711.0448
    ## 1025                  Morocco    Africa 1972      53   16660670   1930.1950
    ## 1026                  Morocco    Africa 1977      56   18396941   2370.6200
    ## 1027                  Morocco    Africa 1982      60   20198730   2702.6204
    ## 1028                  Morocco    Africa 1987      63   22987397   2755.0470
    ## 1029                  Morocco    Africa 1992      65   25798239   2948.0473
    ## 1030                  Morocco    Africa 1997      68   28529501   2982.1019
    ## 1031                  Morocco    Africa 2002      70   31167783   3258.4956
    ## 1032                  Morocco    Africa 2007      71   33757175   3820.1752
    ## 1033               Mozambique    Africa 1952      31    6446316    468.5260
    ## 1034               Mozambique    Africa 1957      34    7038035    495.5868
    ## 1035               Mozambique    Africa 1962      36    7788944    556.6864
    ## 1036               Mozambique    Africa 1967      38    8680909    566.6692
    ## 1037               Mozambique    Africa 1972      40    9809596    724.9178
    ## 1038               Mozambique    Africa 1977      42   11127868    502.3197
    ## 1039               Mozambique    Africa 1982      43   12587223    462.2114
    ## 1040               Mozambique    Africa 1987      43   12891952    389.8762
    ## 1041               Mozambique    Africa 1992      44   13160731    410.8968
    ## 1042               Mozambique    Africa 1997      46   16603334    472.3461
    ## 1043               Mozambique    Africa 2002      44   18473780    633.6179
    ## 1044               Mozambique    Africa 2007      42   19951656    823.6856
    ## 1045                  Myanmar      Asia 1952      36   20092996    331.0000
    ## 1046                  Myanmar      Asia 1957      42   21731844    350.0000
    ## 1047                  Myanmar      Asia 1962      45   23634436    388.0000
    ## 1048                  Myanmar      Asia 1967      49   25870271    349.0000
    ## 1049                  Myanmar      Asia 1972      53   28466390    357.0000
    ## 1050                  Myanmar      Asia 1977      56   31528087    371.0000
    ## 1051                  Myanmar      Asia 1982      58   34680442    424.0000
    ## 1052                  Myanmar      Asia 1987      58   38028578    385.0000
    ## 1053                  Myanmar      Asia 1992      59   40546538    347.0000
    ## 1054                  Myanmar      Asia 1997      60   43247867    415.0000
    ## 1055                  Myanmar      Asia 2002      60   45598081    611.0000
    ## 1056                  Myanmar      Asia 2007      62   47761980    944.0000
    ## 1057                  Namibia    Africa 1952      42     485831   2423.7804
    ## 1058                  Namibia    Africa 1957      45     548080   2621.4481
    ## 1059                  Namibia    Africa 1962      48     621392   3173.2156
    ## 1060                  Namibia    Africa 1967      51     706640   3793.6948
    ## 1061                  Namibia    Africa 1972      54     821782   3746.0809
    ## 1062                  Namibia    Africa 1977      56     977026   3876.4860
    ## 1063                  Namibia    Africa 1982      59    1099010   4191.1005
    ## 1064                  Namibia    Africa 1987      61    1278184   3693.7313
    ## 1065                  Namibia    Africa 1992      62    1554253   3804.5380
    ## 1066                  Namibia    Africa 1997      59    1774766   3899.5243
    ## 1067                  Namibia    Africa 2002      51    1972153   4072.3248
    ## 1068                  Namibia    Africa 2007      53    2055080   4811.0604
    ## 1069                    Nepal      Asia 1952      36    9182536    545.8657
    ## 1070                    Nepal      Asia 1957      38    9682338    597.9364
    ## 1071                    Nepal      Asia 1962      39   10332057    652.3969
    ## 1072                    Nepal      Asia 1967      41   11261690    676.4422
    ## 1073                    Nepal      Asia 1972      44   12412593    674.7881
    ## 1074                    Nepal      Asia 1977      47   13933198    694.1124
    ## 1075                    Nepal      Asia 1982      50   15796314    718.3731
    ## 1076                    Nepal      Asia 1987      53   17917180    775.6325
    ## 1077                    Nepal      Asia 1992      56   20326209    897.7404
    ## 1078                    Nepal      Asia 1997      59   23001113   1010.8921
    ## 1079                    Nepal      Asia 2002      61   25873917   1057.2063
    ## 1080                    Nepal      Asia 2007      64   28901790   1091.3598
    ## 1081              Netherlands    Europe 1952      72   10381988   8941.5719
    ## 1082              Netherlands    Europe 1957      73   11026383  11276.1934
    ## 1083              Netherlands    Europe 1962      73   11805689  12790.8496
    ## 1084              Netherlands    Europe 1967      74   12596822  15363.2514
    ## 1085              Netherlands    Europe 1972      74   13329874  18794.7457
    ## 1086              Netherlands    Europe 1977      75   13852989  21209.0592
    ## 1087              Netherlands    Europe 1982      76   14310401  21399.4605
    ## 1088              Netherlands    Europe 1987      77   14665278  23651.3236
    ## 1089              Netherlands    Europe 1992      77   15174244  26790.9496
    ## 1090              Netherlands    Europe 1997      78   15604464  30246.1306
    ## 1091              Netherlands    Europe 2002      79   16122830  33724.7578
    ## 1092              Netherlands    Europe 2007      80   16570613  36797.9333
    ## 1093              New Zealand   Oceania 1952      69    1994794  10556.5757
    ## 1094              New Zealand   Oceania 1957      70    2229407  12247.3953
    ## 1095              New Zealand   Oceania 1962      71    2488550  13175.6780
    ## 1096              New Zealand   Oceania 1967      72    2728150  14463.9189
    ## 1097              New Zealand   Oceania 1972      72    2929100  16046.0373
    ## 1098              New Zealand   Oceania 1977      72    3164900  16233.7177
    ## 1099              New Zealand   Oceania 1982      74    3210650  17632.4104
    ## 1100              New Zealand   Oceania 1987      74    3317166  19007.1913
    ## 1101              New Zealand   Oceania 1992      76    3437674  18363.3249
    ## 1102              New Zealand   Oceania 1997      78    3676187  21050.4138
    ## 1103              New Zealand   Oceania 2002      79    3908037  23189.8014
    ## 1104              New Zealand   Oceania 2007      80    4115771  25185.0091
    ## 1105                Nicaragua  Americas 1952      42    1165790   3112.3639
    ## 1106                Nicaragua  Americas 1957      45    1358828   3457.4159
    ## 1107                Nicaragua  Americas 1962      49    1590597   3634.3644
    ## 1108                Nicaragua  Americas 1967      52    1865490   4643.3935
    ## 1109                Nicaragua  Americas 1972      55    2182908   4688.5933
    ## 1110                Nicaragua  Americas 1977      57    2554598   5486.3711
    ## 1111                Nicaragua  Americas 1982      59    2979423   3470.3382
    ## 1112                Nicaragua  Americas 1987      62    3344353   2955.9844
    ## 1113                Nicaragua  Americas 1992      66    4017939   2170.1517
    ## 1114                Nicaragua  Americas 1997      68    4609572   2253.0230
    ## 1115                Nicaragua  Americas 2002      71    5146848   2474.5488
    ## 1116                Nicaragua  Americas 2007      73    5675356   2749.3210
    ## 1117                    Niger    Africa 1952      37    3379468    761.8794
    ## 1118                    Niger    Africa 1957      39    3692184    835.5234
    ## 1119                    Niger    Africa 1962      39    4076008    997.7661
    ## 1120                    Niger    Africa 1967      40    4534062   1054.3849
    ## 1121                    Niger    Africa 1972      41    5060262    954.2092
    ## 1122                    Niger    Africa 1977      41    5682086    808.8971
    ## 1123                    Niger    Africa 1982      43    6437188    909.7221
    ## 1124                    Niger    Africa 1987      45    7332638    668.3000
    ## 1125                    Niger    Africa 1992      47    8392818    581.1827
    ## 1126                    Niger    Africa 1997      51    9666252    580.3052
    ## 1127                    Niger    Africa 2002      54   11140655    601.0745
    ## 1128                    Niger    Africa 2007      57   12894865    619.6769
    ## 1129                  Nigeria    Africa 1952      36   33119096   1077.2819
    ## 1130                  Nigeria    Africa 1957      38   37173340   1100.5926
    ## 1131                  Nigeria    Africa 1962      39   41871351   1150.9275
    ## 1132                  Nigeria    Africa 1967      41   47287752   1014.5141
    ## 1133                  Nigeria    Africa 1972      43   53740085   1698.3888
    ## 1134                  Nigeria    Africa 1977      45   62209173   1981.9518
    ## 1135                  Nigeria    Africa 1982      46   73039376   1576.9738
    ## 1136                  Nigeria    Africa 1987      47   81551520   1385.0296
    ## 1137                  Nigeria    Africa 1992      47   93364244   1619.8482
    ## 1138                  Nigeria    Africa 1997      47  106207839   1624.9413
    ## 1139                  Nigeria    Africa 2002      47  119901274   1615.2864
    ## 1140                  Nigeria    Africa 2007      47  135031164   2013.9773
    ## 1141                   Norway    Europe 1952      73    3327728  10095.4217
    ## 1142                   Norway    Europe 1957      73    3491938  11653.9730
    ## 1143                   Norway    Europe 1962      73    3638919  13450.4015
    ## 1144                   Norway    Europe 1967      74    3786019  16361.8765
    ## 1145                   Norway    Europe 1972      74    3933004  18965.0555
    ## 1146                   Norway    Europe 1977      75    4043205  23311.3494
    ## 1147                   Norway    Europe 1982      76    4114787  26298.6353
    ## 1148                   Norway    Europe 1987      76    4186147  31540.9748
    ## 1149                   Norway    Europe 1992      77    4286357  33965.6611
    ## 1150                   Norway    Europe 1997      78    4405672  41283.1643
    ## 1151                   Norway    Europe 2002      79    4535591  44683.9753
    ## 1152                   Norway    Europe 2007      80    4627926  49357.1902
    ## 1153                     Oman      Asia 1952      38     507833   1828.2303
    ## 1154                     Oman      Asia 1957      40     561977   2242.7466
    ## 1155                     Oman      Asia 1962      43     628164   2924.6381
    ## 1156                     Oman      Asia 1967      47     714775   4720.9427
    ## 1157                     Oman      Asia 1972      52     829050  10618.0385
    ## 1158                     Oman      Asia 1977      57    1004533  11848.3439
    ## 1159                     Oman      Asia 1982      63    1301048  12954.7910
    ## 1160                     Oman      Asia 1987      68    1593882  18115.2231
    ## 1161                     Oman      Asia 1992      71    1915208  18616.7069
    ## 1162                     Oman      Asia 1997      72    2283635  19702.0558
    ## 1163                     Oman      Asia 2002      74    2713462  19774.8369
    ## 1164                     Oman      Asia 2007      76    3204897  22316.1929
    ## 1165                 Pakistan      Asia 1952      43   41346560    684.5971
    ## 1166                 Pakistan      Asia 1957      46   46679944    747.0835
    ## 1167                 Pakistan      Asia 1962      48   53100671    803.3427
    ## 1168                 Pakistan      Asia 1967      50   60641899    942.4083
    ## 1169                 Pakistan      Asia 1972      52   69325921   1049.9390
    ## 1170                 Pakistan      Asia 1977      54   78152686   1175.9212
    ## 1171                 Pakistan      Asia 1982      56   91462088   1443.4298
    ## 1172                 Pakistan      Asia 1987      58  105186881   1704.6866
    ## 1173                 Pakistan      Asia 1992      61  120065004   1971.8295
    ## 1174                 Pakistan      Asia 1997      62  135564834   2049.3505
    ## 1175                 Pakistan      Asia 2002      64  153403524   2092.7124
    ## 1176                 Pakistan      Asia 2007      65  169270617   2605.9476
    ## 1177                   Panama  Americas 1952      55     940080   2480.3803
    ## 1178                   Panama  Americas 1957      59    1063506   2961.8009
    ## 1179                   Panama  Americas 1962      62    1215725   3536.5403
    ## 1180                   Panama  Americas 1967      64    1405486   4421.0091
    ## 1181                   Panama  Americas 1972      66    1616384   5364.2497
    ## 1182                   Panama  Americas 1977      69    1839782   5351.9121
    ## 1183                   Panama  Americas 1982      70    2036305   7009.6016
    ## 1184                   Panama  Americas 1987      72    2253639   7034.7792
    ## 1185                   Panama  Americas 1992      72    2484997   6618.7431
    ## 1186                   Panama  Americas 1997      74    2734531   7113.6923
    ## 1187                   Panama  Americas 2002      75    2990875   7356.0319
    ## 1188                   Panama  Americas 2007      76    3242173   9809.1856
    ## 1189                 Paraguay  Americas 1952      63    1555876   1952.3087
    ## 1190                 Paraguay  Americas 1957      63    1770902   2046.1547
    ## 1191                 Paraguay  Americas 1962      64    2009813   2148.0271
    ## 1192                 Paraguay  Americas 1967      65    2287985   2299.3763
    ## 1193                 Paraguay  Americas 1972      66    2614104   2523.3380
    ## 1194                 Paraguay  Americas 1977      66    2984494   3248.3733
    ## 1195                 Paraguay  Americas 1982      67    3366439   4258.5036
    ## 1196                 Paraguay  Americas 1987      67    3886512   3998.8757
    ## 1197                 Paraguay  Americas 1992      68    4483945   4196.4111
    ## 1198                 Paraguay  Americas 1997      69    5154123   4247.4003
    ## 1199                 Paraguay  Americas 2002      71    5884491   3783.6742
    ## 1200                 Paraguay  Americas 2007      72    6667147   4172.8385
    ## 1201                     Peru  Americas 1952      44    8025700   3758.5234
    ## 1202                     Peru  Americas 1957      46    9146100   4245.2567
    ## 1203                     Peru  Americas 1962      49   10516500   4957.0380
    ## 1204                     Peru  Americas 1967      51   12132200   5788.0933
    ## 1205                     Peru  Americas 1972      55   13954700   5937.8273
    ## 1206                     Peru  Americas 1977      58   15990099   6281.2909
    ## 1207                     Peru  Americas 1982      61   18125129   6434.5018
    ## 1208                     Peru  Americas 1987      64   20195924   6360.9434
    ## 1209                     Peru  Americas 1992      66   22430449   4446.3809
    ## 1210                     Peru  Americas 1997      68   24748122   5838.3477
    ## 1211                     Peru  Americas 2002      70   26769436   5909.0201
    ## 1212                     Peru  Americas 2007      71   28674757   7408.9056
    ## 1213              Philippines      Asia 1952      48   22438691   1272.8810
    ## 1214              Philippines      Asia 1957      51   26072194   1547.9448
    ## 1215              Philippines      Asia 1962      55   30325264   1649.5522
    ## 1216              Philippines      Asia 1967      56   35356600   1814.1274
    ## 1217              Philippines      Asia 1972      58   40850141   1989.3741
    ## 1218              Philippines      Asia 1977      60   46850962   2373.2043
    ## 1219              Philippines      Asia 1982      62   53456774   2603.2738
    ## 1220              Philippines      Asia 1987      64   60017788   2189.6350
    ## 1221              Philippines      Asia 1992      66   67185766   2279.3240
    ## 1222              Philippines      Asia 1997      69   75012988   2536.5349
    ## 1223              Philippines      Asia 2002      70   82995088   2650.9211
    ## 1224              Philippines      Asia 2007      72   91077287   3190.4810
    ## 1225                   Poland    Europe 1952      61   25730551   4029.3297
    ## 1226                   Poland    Europe 1957      66   28235346   4734.2530
    ## 1227                   Poland    Europe 1962      68   30329617   5338.7521
    ## 1228                   Poland    Europe 1967      70   31785378   6557.1528
    ## 1229                   Poland    Europe 1972      71   33039545   8006.5070
    ## 1230                   Poland    Europe 1977      71   34621254   9508.1415
    ## 1231                   Poland    Europe 1982      71   36227381   8451.5310
    ## 1232                   Poland    Europe 1987      71   37740710   9082.3512
    ## 1233                   Poland    Europe 1992      71   38370697   7738.8812
    ## 1234                   Poland    Europe 1997      73   38654957  10159.5837
    ## 1235                   Poland    Europe 2002      75   38625976  12002.2391
    ## 1236                   Poland    Europe 2007      76   38518241  15389.9247
    ## 1237                 Portugal    Europe 1952      60    8526050   3068.3199
    ## 1238                 Portugal    Europe 1957      62    8817650   3774.5717
    ## 1239                 Portugal    Europe 1962      64    9019800   4727.9549
    ## 1240                 Portugal    Europe 1967      67    9103000   6361.5180
    ## 1241                 Portugal    Europe 1972      69    8970450   9022.2474
    ## 1242                 Portugal    Europe 1977      70    9662600  10172.4857
    ## 1243                 Portugal    Europe 1982      73    9859650  11753.8429
    ## 1244                 Portugal    Europe 1987      74    9915289  13039.3088
    ## 1245                 Portugal    Europe 1992      75    9927680  16207.2666
    ## 1246                 Portugal    Europe 1997      76   10156415  17641.0316
    ## 1247                 Portugal    Europe 2002      77   10433867  19970.9079
    ## 1248                 Portugal    Europe 2007      78   10642836  20509.6478
    ## 1249              Puerto Rico  Americas 1952      64    2227000   3081.9598
    ## 1250              Puerto Rico  Americas 1957      69    2260000   3907.1562
    ## 1251              Puerto Rico  Americas 1962      70    2448046   5108.3446
    ## 1252              Puerto Rico  Americas 1967      71    2648961   6929.2777
    ## 1253              Puerto Rico  Americas 1972      72    2847132   9123.0417
    ## 1254              Puerto Rico  Americas 1977      73    3080828   9770.5249
    ## 1255              Puerto Rico  Americas 1982      74    3279001  10330.9891
    ## 1256              Puerto Rico  Americas 1987      75    3444468  12281.3419
    ## 1257              Puerto Rico  Americas 1992      74    3585176  14641.5871
    ## 1258              Puerto Rico  Americas 1997      75    3759430  16999.4333
    ## 1259              Puerto Rico  Americas 2002      78    3859606  18855.6062
    ## 1260              Puerto Rico  Americas 2007      79    3942491  19328.7090
    ## 1261                  Reunion    Africa 1952      53     257700   2718.8853
    ## 1262                  Reunion    Africa 1957      55     308700   2769.4518
    ## 1263                  Reunion    Africa 1962      58     358900   3173.7233
    ## 1264                  Reunion    Africa 1967      61     414024   4021.1757
    ## 1265                  Reunion    Africa 1972      64     461633   5047.6586
    ## 1266                  Reunion    Africa 1977      67     492095   4319.8041
    ## 1267                  Reunion    Africa 1982      70     517810   5267.2194
    ## 1268                  Reunion    Africa 1987      72     562035   5303.3775
    ## 1269                  Reunion    Africa 1992      74     622191   6101.2558
    ## 1270                  Reunion    Africa 1997      75     684810   6071.9414
    ## 1271                  Reunion    Africa 2002      76     743981   6316.1652
    ## 1272                  Reunion    Africa 2007      76     798094   7670.1226
    ## 1273                  Romania    Europe 1952      61   16630000   3144.6132
    ## 1274                  Romania    Europe 1957      64   17829327   3943.3702
    ## 1275                  Romania    Europe 1962      67   18680721   4734.9976
    ## 1276                  Romania    Europe 1967      67   19284814   6470.8665
    ## 1277                  Romania    Europe 1972      69   20662648   8011.4144
    ## 1278                  Romania    Europe 1977      69   21658597   9356.3972
    ## 1279                  Romania    Europe 1982      70   22356726   9605.3141
    ## 1280                  Romania    Europe 1987      70   22686371   9696.2733
    ## 1281                  Romania    Europe 1992      69   22797027   6598.4099
    ## 1282                  Romania    Europe 1997      70   22562458   7346.5476
    ## 1283                  Romania    Europe 2002      71   22404337   7885.3601
    ## 1284                  Romania    Europe 2007      72   22276056  10808.4756
    ## 1285                   Rwanda    Africa 1952      40    2534927    493.3239
    ## 1286                   Rwanda    Africa 1957      42    2822082    540.2894
    ## 1287                   Rwanda    Africa 1962      43    3051242    597.4731
    ## 1288                   Rwanda    Africa 1967      44    3451079    510.9637
    ## 1289                   Rwanda    Africa 1972      45    3992121    590.5807
    ## 1290                   Rwanda    Africa 1977      45    4657072    670.0806
    ## 1291                   Rwanda    Africa 1982      46    5507565    881.5706
    ## 1292                   Rwanda    Africa 1987      44    6349365    847.9912
    ## 1293                   Rwanda    Africa 1992      24    7290203    737.0686
    ## 1294                   Rwanda    Africa 1997      36    7212583    589.9445
    ## 1295                   Rwanda    Africa 2002      43    7852401    785.6538
    ## 1296                   Rwanda    Africa 2007      46    8860588    863.0885
    ## 1297    Sao Tome and Principe    Africa 1952      46      60011    879.5836
    ## 1298    Sao Tome and Principe    Africa 1957      49      61325    860.7369
    ## 1299    Sao Tome and Principe    Africa 1962      52      65345   1071.5511
    ## 1300    Sao Tome and Principe    Africa 1967      54      70787   1384.8406
    ## 1301    Sao Tome and Principe    Africa 1972      56      76595   1532.9853
    ## 1302    Sao Tome and Principe    Africa 1977      59      86796   1737.5617
    ## 1303    Sao Tome and Principe    Africa 1982      60      98593   1890.2181
    ## 1304    Sao Tome and Principe    Africa 1987      62     110812   1516.5255
    ## 1305    Sao Tome and Principe    Africa 1992      63     125911   1428.7778
    ## 1306    Sao Tome and Principe    Africa 1997      63     145608   1339.0760
    ## 1307    Sao Tome and Principe    Africa 2002      64     170372   1353.0924
    ## 1308    Sao Tome and Principe    Africa 2007      66     199579   1598.4351
    ## 1309             Saudi Arabia      Asia 1952      40    4005677   6459.5548
    ## 1310             Saudi Arabia      Asia 1957      43    4419650   8157.5912
    ## 1311             Saudi Arabia      Asia 1962      46    4943029  11626.4197
    ## 1312             Saudi Arabia      Asia 1967      50    5618198  16903.0489
    ## 1313             Saudi Arabia      Asia 1972      54    6472756  24837.4287
    ## 1314             Saudi Arabia      Asia 1977      59    8128505  34167.7626
    ## 1315             Saudi Arabia      Asia 1982      63   11254672  33693.1753
    ## 1316             Saudi Arabia      Asia 1987      66   14619745  21198.2614
    ## 1317             Saudi Arabia      Asia 1992      69   16945857  24841.6178
    ## 1318             Saudi Arabia      Asia 1997      71   21229759  20586.6902
    ## 1319             Saudi Arabia      Asia 2002      72   24501530  19014.5412
    ## 1320             Saudi Arabia      Asia 2007      73   27601038  21654.8319
    ## 1321                  Senegal    Africa 1952      37    2755589   1450.3570
    ## 1322                  Senegal    Africa 1957      39    3054547   1567.6530
    ## 1323                  Senegal    Africa 1962      41    3430243   1654.9887
    ## 1324                  Senegal    Africa 1967      44    3965841   1612.4046
    ## 1325                  Senegal    Africa 1972      46    4588696   1597.7121
    ## 1326                  Senegal    Africa 1977      49    5260855   1561.7691
    ## 1327                  Senegal    Africa 1982      52    6147783   1518.4800
    ## 1328                  Senegal    Africa 1987      56    7171347   1441.7207
    ## 1329                  Senegal    Africa 1992      58    8307920   1367.8994
    ## 1330                  Senegal    Africa 1997      60    9535314   1392.3683
    ## 1331                  Senegal    Africa 2002      62   10870037   1519.6353
    ## 1332                  Senegal    Africa 2007      63   12267493   1712.4721
    ## 1333                   Serbia    Europe 1952      58    6860147   3581.4594
    ## 1334                   Serbia    Europe 1957      62    7271135   4981.0909
    ## 1335                   Serbia    Europe 1962      65    7616060   6289.6292
    ## 1336                   Serbia    Europe 1967      67    7971222   7991.7071
    ## 1337                   Serbia    Europe 1972      69    8313288  10522.0675
    ## 1338                   Serbia    Europe 1977      70    8686367  12980.6696
    ## 1339                   Serbia    Europe 1982      70    9032824  15181.0927
    ## 1340                   Serbia    Europe 1987      71    9230783  15870.8785
    ## 1341                   Serbia    Europe 1992      72    9826397   9325.0682
    ## 1342                   Serbia    Europe 1997      72   10336594   7914.3203
    ## 1343                   Serbia    Europe 2002      73   10111559   7236.0753
    ## 1344                   Serbia    Europe 2007      74   10150265   9786.5347
    ## 1345             Sierra Leone    Africa 1952      30    2143249    879.7877
    ## 1346             Sierra Leone    Africa 1957      32    2295678   1004.4844
    ## 1347             Sierra Leone    Africa 1962      33    2467895   1116.6399
    ## 1348             Sierra Leone    Africa 1967      34    2662190   1206.0435
    ## 1349             Sierra Leone    Africa 1972      35    2879013   1353.7598
    ## 1350             Sierra Leone    Africa 1977      37    3140897   1348.2852
    ## 1351             Sierra Leone    Africa 1982      38    3464522   1465.0108
    ## 1352             Sierra Leone    Africa 1987      40    3868905   1294.4478
    ## 1353             Sierra Leone    Africa 1992      38    4260884   1068.6963
    ## 1354             Sierra Leone    Africa 1997      40    4578212    574.6482
    ## 1355             Sierra Leone    Africa 2002      41    5359092    699.4897
    ## 1356             Sierra Leone    Africa 2007      43    6144562    862.5408
    ## 1357                Singapore      Asia 1952      60    1127000   2315.1382
    ## 1358                Singapore      Asia 1957      63    1445929   2843.1044
    ## 1359                Singapore      Asia 1962      66    1750200   3674.7356
    ## 1360                Singapore      Asia 1967      68    1977600   4977.4185
    ## 1361                Singapore      Asia 1972      70    2152400   8597.7562
    ## 1362                Singapore      Asia 1977      71    2325300  11210.0895
    ## 1363                Singapore      Asia 1982      72    2651869  15169.1611
    ## 1364                Singapore      Asia 1987      74    2794552  18861.5308
    ## 1365                Singapore      Asia 1992      76    3235865  24769.8912
    ## 1366                Singapore      Asia 1997      77    3802309  33519.4766
    ## 1367                Singapore      Asia 2002      79    4197776  36023.1054
    ## 1368                Singapore      Asia 2007      80    4553009  47143.1796
    ## 1369          Slovak Republic    Europe 1952      64    3558137   5074.6591
    ## 1370          Slovak Republic    Europe 1957      67    3844277   6093.2630
    ## 1371          Slovak Republic    Europe 1962      70    4237384   7481.1076
    ## 1372          Slovak Republic    Europe 1967      71    4442238   8412.9024
    ## 1373          Slovak Republic    Europe 1972      70    4593433   9674.1676
    ## 1374          Slovak Republic    Europe 1977      70    4827803  10922.6640
    ## 1375          Slovak Republic    Europe 1982      71    5048043  11348.5459
    ## 1376          Slovak Republic    Europe 1987      71    5199318  12037.2676
    ## 1377          Slovak Republic    Europe 1992      71    5302888   9498.4677
    ## 1378          Slovak Republic    Europe 1997      73    5383010  12126.2306
    ## 1379          Slovak Republic    Europe 2002      74    5410052  13638.7784
    ## 1380          Slovak Republic    Europe 2007      75    5447502  18678.3144
    ## 1381                 Slovenia    Europe 1952      66    1489518   4215.0417
    ## 1382                 Slovenia    Europe 1957      68    1533070   5862.2766
    ## 1383                 Slovenia    Europe 1962      69    1582962   7402.3034
    ## 1384                 Slovenia    Europe 1967      69    1646912   9405.4894
    ## 1385                 Slovenia    Europe 1972      70    1694510  12383.4862
    ## 1386                 Slovenia    Europe 1977      71    1746919  15277.0302
    ## 1387                 Slovenia    Europe 1982      71    1861252  17866.7218
    ## 1388                 Slovenia    Europe 1987      72    1945870  18678.5349
    ## 1389                 Slovenia    Europe 1992      74    1999210  14214.7168
    ## 1390                 Slovenia    Europe 1997      75    2011612  17161.1073
    ## 1391                 Slovenia    Europe 2002      77    2011497  20660.0194
    ## 1392                 Slovenia    Europe 2007      78    2009245  25768.2576
    ## 1393                  Somalia    Africa 1952      33    2526994   1135.7498
    ## 1394                  Somalia    Africa 1957      35    2780415   1258.1474
    ## 1395                  Somalia    Africa 1962      37    3080153   1369.4883
    ## 1396                  Somalia    Africa 1967      39    3428839   1284.7332
    ## 1397                  Somalia    Africa 1972      41    3840161   1254.5761
    ## 1398                  Somalia    Africa 1977      42    4353666   1450.9925
    ## 1399                  Somalia    Africa 1982      43    5828892   1176.8070
    ## 1400                  Somalia    Africa 1987      45    6921858   1093.2450
    ## 1401                  Somalia    Africa 1992      40    6099799    926.9603
    ## 1402                  Somalia    Africa 1997      44    6633514    930.5964
    ## 1403                  Somalia    Africa 2002      46    7753310    882.0818
    ## 1404                  Somalia    Africa 2007      48    9118773    926.1411
    ## 1405             South Africa    Africa 1952      45   14264935   4725.2955
    ## 1406             South Africa    Africa 1957      48   16151549   5487.1042
    ## 1407             South Africa    Africa 1962      50   18356657   5768.7297
    ## 1408             South Africa    Africa 1967      52   20997321   7114.4780
    ## 1409             South Africa    Africa 1972      54   23935810   7765.9626
    ## 1410             South Africa    Africa 1977      56   27129932   8028.6514
    ## 1411             South Africa    Africa 1982      58   31140029   8568.2662
    ## 1412             South Africa    Africa 1987      61   35933379   7825.8234
    ## 1413             South Africa    Africa 1992      62   39964159   7225.0693
    ## 1414             South Africa    Africa 1997      60   42835005   7479.1882
    ## 1415             South Africa    Africa 2002      53   44433622   7710.9464
    ## 1416             South Africa    Africa 2007      49   43997828   9269.6578
    ## 1417                    Spain    Europe 1952      65   28549870   3834.0347
    ## 1418                    Spain    Europe 1957      67   29841614   4564.8024
    ## 1419                    Spain    Europe 1962      70   31158061   5693.8439
    ## 1420                    Spain    Europe 1967      71   32850275   7993.5123
    ## 1421                    Spain    Europe 1972      73   34513161  10638.7513
    ## 1422                    Spain    Europe 1977      74   36439000  13236.9212
    ## 1423                    Spain    Europe 1982      76   37983310  13926.1700
    ## 1424                    Spain    Europe 1987      77   38880702  15764.9831
    ## 1425                    Spain    Europe 1992      78   39549438  18603.0645
    ## 1426                    Spain    Europe 1997      79   39855442  20445.2990
    ## 1427                    Spain    Europe 2002      80   40152517  24835.4717
    ## 1428                    Spain    Europe 2007      81   40448191  28821.0637
    ## 1429                Sri Lanka      Asia 1952      58    7982342   1083.5320
    ## 1430                Sri Lanka      Asia 1957      61    9128546   1072.5466
    ## 1431                Sri Lanka      Asia 1962      62   10421936   1074.4720
    ## 1432                Sri Lanka      Asia 1967      64   11737396   1135.5143
    ## 1433                Sri Lanka      Asia 1972      65   13016733   1213.3955
    ## 1434                Sri Lanka      Asia 1977      66   14116836   1348.7757
    ## 1435                Sri Lanka      Asia 1982      69   15410151   1648.0798
    ## 1436                Sri Lanka      Asia 1987      69   16495304   1876.7668
    ## 1437                Sri Lanka      Asia 1992      70   17587060   2153.7392
    ## 1438                Sri Lanka      Asia 1997      70   18698655   2664.4773
    ## 1439                Sri Lanka      Asia 2002      71   19576783   3015.3788
    ## 1440                Sri Lanka      Asia 2007      72   20378239   3970.0954
    ## 1441                    Sudan    Africa 1952      39    8504667   1615.9911
    ## 1442                    Sudan    Africa 1957      40    9753392   1770.3371
    ## 1443                    Sudan    Africa 1962      41   11183227   1959.5938
    ## 1444                    Sudan    Africa 1967      43   12716129   1687.9976
    ## 1445                    Sudan    Africa 1972      45   14597019   1659.6528
    ## 1446                    Sudan    Africa 1977      48   17104986   2202.9884
    ## 1447                    Sudan    Africa 1982      50   20367053   1895.5441
    ## 1448                    Sudan    Africa 1987      52   24725960   1507.8192
    ## 1449                    Sudan    Africa 1992      54   28227588   1492.1970
    ## 1450                    Sudan    Africa 1997      55   32160729   1632.2108
    ## 1451                    Sudan    Africa 2002      56   37090298   1993.3983
    ## 1452                    Sudan    Africa 2007      59   42292929   2602.3950
    ## 1453                Swaziland    Africa 1952      41     290243   1148.3766
    ## 1454                Swaziland    Africa 1957      43     326741   1244.7084
    ## 1455                Swaziland    Africa 1962      45     370006   1856.1821
    ## 1456                Swaziland    Africa 1967      47     420690   2613.1017
    ## 1457                Swaziland    Africa 1972      50     480105   3364.8366
    ## 1458                Swaziland    Africa 1977      53     551425   3781.4106
    ## 1459                Swaziland    Africa 1982      56     649901   3895.3840
    ## 1460                Swaziland    Africa 1987      58     779348   3984.8398
    ## 1461                Swaziland    Africa 1992      58     962344   3553.0224
    ## 1462                Swaziland    Africa 1997      54    1054486   3876.7685
    ## 1463                Swaziland    Africa 2002      44    1130269   4128.1169
    ## 1464                Swaziland    Africa 2007      40    1133066   4513.4806
    ## 1465                   Sweden    Europe 1952      72    7124673   8527.8447
    ## 1466                   Sweden    Europe 1957      72    7363802   9911.8782
    ## 1467                   Sweden    Europe 1962      73    7561588  12329.4419
    ## 1468                   Sweden    Europe 1967      74    7867931  15258.2970
    ## 1469                   Sweden    Europe 1972      75    8122293  17832.0246
    ## 1470                   Sweden    Europe 1977      75    8251648  18855.7252
    ## 1471                   Sweden    Europe 1982      76    8325260  20667.3812
    ## 1472                   Sweden    Europe 1987      77    8421403  23586.9293
    ## 1473                   Sweden    Europe 1992      78    8718867  23880.0168
    ## 1474                   Sweden    Europe 1997      79    8897619  25266.5950
    ## 1475                   Sweden    Europe 2002      80    8954175  29341.6309
    ## 1476                   Sweden    Europe 2007      81    9031088  33859.7484
    ## 1477              Switzerland    Europe 1952      70    4815000  14734.2327
    ## 1478              Switzerland    Europe 1957      71    5126000  17909.4897
    ## 1479              Switzerland    Europe 1962      71    5666000  20431.0927
    ## 1480              Switzerland    Europe 1967      73    6063000  22966.1443
    ## 1481              Switzerland    Europe 1972      74    6401400  27195.1130
    ## 1482              Switzerland    Europe 1977      75    6316424  26982.2905
    ## 1483              Switzerland    Europe 1982      76    6468126  28397.7151
    ## 1484              Switzerland    Europe 1987      77    6649942  30281.7046
    ## 1485              Switzerland    Europe 1992      78    6995447  31871.5303
    ## 1486              Switzerland    Europe 1997      79    7193761  32135.3230
    ## 1487              Switzerland    Europe 2002      81    7361757  34480.9577
    ## 1488              Switzerland    Europe 2007      82    7554661  37506.4191
    ## 1489                    Syria      Asia 1952      46    3661549   1643.4854
    ## 1490                    Syria      Asia 1957      48    4149908   2117.2349
    ## 1491                    Syria      Asia 1962      50    4834621   2193.0371
    ## 1492                    Syria      Asia 1967      54    5680812   1881.9236
    ## 1493                    Syria      Asia 1972      57    6701172   2571.4230
    ## 1494                    Syria      Asia 1977      61    7932503   3195.4846
    ## 1495                    Syria      Asia 1982      65    9410494   3761.8377
    ## 1496                    Syria      Asia 1987      67   11242847   3116.7743
    ## 1497                    Syria      Asia 1992      69   13219062   3340.5428
    ## 1498                    Syria      Asia 1997      72   15081016   4014.2390
    ## 1499                    Syria      Asia 2002      73   17155814   4090.9253
    ## 1500                    Syria      Asia 2007      74   19314747   4184.5481
    ## 1501                   Taiwan      Asia 1952      58    8550362   1206.9479
    ## 1502                   Taiwan      Asia 1957      62   10164215   1507.8613
    ## 1503                   Taiwan      Asia 1962      65   11918938   1822.8790
    ## 1504                   Taiwan      Asia 1967      68   13648692   2643.8587
    ## 1505                   Taiwan      Asia 1972      69   15226039   4062.5239
    ## 1506                   Taiwan      Asia 1977      71   16785196   5596.5198
    ## 1507                   Taiwan      Asia 1982      72   18501390   7426.3548
    ## 1508                   Taiwan      Asia 1987      73   19757799  11054.5618
    ## 1509                   Taiwan      Asia 1992      74   20686918  15215.6579
    ## 1510                   Taiwan      Asia 1997      75   21628605  20206.8210
    ## 1511                   Taiwan      Asia 2002      77   22454239  23235.4233
    ## 1512                   Taiwan      Asia 2007      78   23174294  28718.2768
    ## 1513                 Tanzania    Africa 1952      41    8322925    716.6501
    ## 1514                 Tanzania    Africa 1957      43    9452826    698.5356
    ## 1515                 Tanzania    Africa 1962      44   10863958    722.0038
    ## 1516                 Tanzania    Africa 1967      46   12607312    848.2187
    ## 1517                 Tanzania    Africa 1972      48   14706593    915.9851
    ## 1518                 Tanzania    Africa 1977      50   17129565    962.4923
    ## 1519                 Tanzania    Africa 1982      51   19844382    874.2426
    ## 1520                 Tanzania    Africa 1987      52   23040630    831.8221
    ## 1521                 Tanzania    Africa 1992      50   26605473    825.6825
    ## 1522                 Tanzania    Africa 1997      48   30686889    789.1862
    ## 1523                 Tanzania    Africa 2002      50   34593779    899.0742
    ## 1524                 Tanzania    Africa 2007      53   38139640   1107.4822
    ## 1525                 Thailand      Asia 1952      51   21289402    757.7974
    ## 1526                 Thailand      Asia 1957      54   25041917    793.5774
    ## 1527                 Thailand      Asia 1962      56   29263397   1002.1992
    ## 1528                 Thailand      Asia 1967      58   34024249   1295.4607
    ## 1529                 Thailand      Asia 1972      60   39276153   1524.3589
    ## 1530                 Thailand      Asia 1977      62   44148285   1961.2246
    ## 1531                 Thailand      Asia 1982      65   48827160   2393.2198
    ## 1532                 Thailand      Asia 1987      66   52910342   2982.6538
    ## 1533                 Thailand      Asia 1992      67   56667095   4616.8965
    ## 1534                 Thailand      Asia 1997      68   60216677   5852.6255
    ## 1535                 Thailand      Asia 2002      69   62806748   5913.1875
    ## 1536                 Thailand      Asia 2007      71   65068149   7458.3963
    ## 1537                     Togo    Africa 1952      39    1219113    859.8087
    ## 1538                     Togo    Africa 1957      41    1357445    925.9083
    ## 1539                     Togo    Africa 1962      44    1528098   1067.5348
    ## 1540                     Togo    Africa 1967      47    1735550   1477.5968
    ## 1541                     Togo    Africa 1972      50    2056351   1649.6602
    ## 1542                     Togo    Africa 1977      53    2308582   1532.7770
    ## 1543                     Togo    Africa 1982      55    2644765   1344.5780
    ## 1544                     Togo    Africa 1987      57    3154264   1202.2014
    ## 1545                     Togo    Africa 1992      58    3747553   1034.2989
    ## 1546                     Togo    Africa 1997      58    4320890    982.2869
    ## 1547                     Togo    Africa 2002      58    4977378    886.2206
    ## 1548                     Togo    Africa 2007      58    5701579    882.9699
    ## 1549      Trinidad and Tobago  Americas 1952      59     662850   3023.2719
    ## 1550      Trinidad and Tobago  Americas 1957      62     764900   4100.3934
    ## 1551      Trinidad and Tobago  Americas 1962      65     887498   4997.5240
    ## 1552      Trinidad and Tobago  Americas 1967      65     960155   5621.3685
    ## 1553      Trinidad and Tobago  Americas 1972      66     975199   6619.5514
    ## 1554      Trinidad and Tobago  Americas 1977      68    1039009   7899.5542
    ## 1555      Trinidad and Tobago  Americas 1982      69    1116479   9119.5286
    ## 1556      Trinidad and Tobago  Americas 1987      70    1191336   7388.5978
    ## 1557      Trinidad and Tobago  Americas 1992      70    1183669   7370.9909
    ## 1558      Trinidad and Tobago  Americas 1997      69    1138101   8792.5731
    ## 1559      Trinidad and Tobago  Americas 2002      69    1101832  11460.6002
    ## 1560      Trinidad and Tobago  Americas 2007      70    1056608  18008.5092
    ## 1561                  Tunisia    Africa 1952      45    3647735   1468.4756
    ## 1562                  Tunisia    Africa 1957      47    3950849   1395.2325
    ## 1563                  Tunisia    Africa 1962      50    4286552   1660.3032
    ## 1564                  Tunisia    Africa 1967      52    4786986   1932.3602
    ## 1565                  Tunisia    Africa 1972      56    5303507   2753.2860
    ## 1566                  Tunisia    Africa 1977      60    6005061   3120.8768
    ## 1567                  Tunisia    Africa 1982      64    6734098   3560.2332
    ## 1568                  Tunisia    Africa 1987      67    7724976   3810.4193
    ## 1569                  Tunisia    Africa 1992      70    8523077   4332.7202
    ## 1570                  Tunisia    Africa 1997      72    9231669   4876.7986
    ## 1571                  Tunisia    Africa 2002      73    9770575   5722.8957
    ## 1572                  Tunisia    Africa 2007      74   10276158   7092.9230
    ## 1573                   Turkey    Europe 1952      44   22235677   1969.1010
    ## 1574                   Turkey    Europe 1957      48   25670939   2218.7543
    ## 1575                   Turkey    Europe 1962      52   29788695   2322.8699
    ## 1576                   Turkey    Europe 1967      54   33411317   2826.3564
    ## 1577                   Turkey    Europe 1972      57   37492953   3450.6964
    ## 1578                   Turkey    Europe 1977      60   42404033   4269.1223
    ## 1579                   Turkey    Europe 1982      61   47328791   4241.3563
    ## 1580                   Turkey    Europe 1987      63   52881328   5089.0437
    ## 1581                   Turkey    Europe 1992      66   58179144   5678.3483
    ## 1582                   Turkey    Europe 1997      69   63047647   6601.4299
    ## 1583                   Turkey    Europe 2002      71   67308928   6508.0857
    ## 1584                   Turkey    Europe 2007      72   71158647   8458.2764
    ## 1585                   Uganda    Africa 1952      40    5824797    734.7535
    ## 1586                   Uganda    Africa 1957      43    6675501    774.3711
    ## 1587                   Uganda    Africa 1962      45    7688797    767.2717
    ## 1588                   Uganda    Africa 1967      48    8900294    908.9185
    ## 1589                   Uganda    Africa 1972      51   10190285    950.7359
    ## 1590                   Uganda    Africa 1977      50   11457758    843.7331
    ## 1591                   Uganda    Africa 1982      50   12939400    682.2662
    ## 1592                   Uganda    Africa 1987      52   15283050    617.7244
    ## 1593                   Uganda    Africa 1992      49   18252190    644.1708
    ## 1594                   Uganda    Africa 1997      45   21210254    816.5591
    ## 1595                   Uganda    Africa 2002      48   24739869    927.7210
    ## 1596                   Uganda    Africa 2007      52   29170398   1056.3801
    ## 1597           United Kingdom    Europe 1952      69   50430000   9979.5085
    ## 1598           United Kingdom    Europe 1957      70   51430000  11283.1779
    ## 1599           United Kingdom    Europe 1962      71   53292000  12477.1771
    ## 1600           United Kingdom    Europe 1967      71   54959000  14142.8509
    ## 1601           United Kingdom    Europe 1972      72   56079000  15895.1164
    ## 1602           United Kingdom    Europe 1977      73   56179000  17428.7485
    ## 1603           United Kingdom    Europe 1982      74   56339704  18232.4245
    ## 1604           United Kingdom    Europe 1987      75   56981620  21664.7877
    ## 1605           United Kingdom    Europe 1992      76   57866349  22705.0925
    ## 1606           United Kingdom    Europe 1997      77   58808266  26074.5314
    ## 1607           United Kingdom    Europe 2002      78   59912431  29478.9992
    ## 1608           United Kingdom    Europe 2007      79   60776238  33203.2613
    ## 1609            United States  Americas 1952      68  157553000  13990.4821
    ## 1610            United States  Americas 1957      69  171984000  14847.1271
    ## 1611            United States  Americas 1962      70  186538000  16173.1459
    ## 1612            United States  Americas 1967      71  198712000  19530.3656
    ## 1613            United States  Americas 1972      71  209896000  21806.0359
    ## 1614            United States  Americas 1977      73  220239000  24072.6321
    ## 1615            United States  Americas 1982      75  232187835  25009.5591
    ## 1616            United States  Americas 1987      75  242803533  29884.3504
    ## 1617            United States  Americas 1992      76  256894189  32003.9322
    ## 1618            United States  Americas 1997      77  272911760  35767.4330
    ## 1619            United States  Americas 2002      77  287675526  39097.0995
    ## 1620            United States  Americas 2007      78  301139947  42951.6531
    ## 1621                  Uruguay  Americas 1952      66    2252965   5716.7667
    ## 1622                  Uruguay  Americas 1957      67    2424959   6150.7730
    ## 1623                  Uruguay  Americas 1962      68    2598466   5603.3577
    ## 1624                  Uruguay  Americas 1967      68    2748579   5444.6196
    ## 1625                  Uruguay  Americas 1972      69    2829526   5703.4089
    ## 1626                  Uruguay  Americas 1977      69    2873520   6504.3397
    ## 1627                  Uruguay  Americas 1982      71    2953997   6920.2231
    ## 1628                  Uruguay  Americas 1987      72    3045153   7452.3990
    ## 1629                  Uruguay  Americas 1992      73    3149262   8137.0048
    ## 1630                  Uruguay  Americas 1997      74    3262838   9230.2407
    ## 1631                  Uruguay  Americas 2002      75    3363085   7727.0020
    ## 1632                  Uruguay  Americas 2007      76    3447496  10611.4630
    ## 1633                Venezuela  Americas 1952      55    5439568   7689.7998
    ## 1634                Venezuela  Americas 1957      58    6702668   9802.4665
    ## 1635                Venezuela  Americas 1962      61    8143375   8422.9742
    ## 1636                Venezuela  Americas 1967      63    9709552   9541.4742
    ## 1637                Venezuela  Americas 1972      66   11515649  10505.2597
    ## 1638                Venezuela  Americas 1977      67   13503563  13143.9510
    ## 1639                Venezuela  Americas 1982      69   15620766  11152.4101
    ## 1640                Venezuela  Americas 1987      70   17910182   9883.5846
    ## 1641                Venezuela  Americas 1992      71   20265563  10733.9263
    ## 1642                Venezuela  Americas 1997      72   22374398  10165.4952
    ## 1643                Venezuela  Americas 2002      73   24287670   8605.0478
    ## 1644                Venezuela  Americas 2007      74   26084662  11415.8057
    ## 1645                  Vietnam      Asia 1952      40   26246839    605.0665
    ## 1646                  Vietnam      Asia 1957      43   28998543    676.2854
    ## 1647                  Vietnam      Asia 1962      45   33796140    772.0492
    ## 1648                  Vietnam      Asia 1967      48   39463910    637.1233
    ## 1649                  Vietnam      Asia 1972      50   44655014    699.5016
    ## 1650                  Vietnam      Asia 1977      56   50533506    713.5371
    ## 1651                  Vietnam      Asia 1982      59   56142181    707.2358
    ## 1652                  Vietnam      Asia 1987      63   62826491    820.7994
    ## 1653                  Vietnam      Asia 1992      68   69940728    989.0231
    ## 1654                  Vietnam      Asia 1997      71   76048996   1385.8968
    ## 1655                  Vietnam      Asia 2002      73   80908147   1764.4567
    ## 1656                  Vietnam      Asia 2007      74   85262356   2441.5764
    ## 1657       West Bank and Gaza      Asia 1952      43    1030585   1515.5923
    ## 1658       West Bank and Gaza      Asia 1957      46    1070439   1827.0677
    ## 1659       West Bank and Gaza      Asia 1962      48    1133134   2198.9563
    ## 1660       West Bank and Gaza      Asia 1967      52    1142636   2649.7150
    ## 1661       West Bank and Gaza      Asia 1972      57    1089572   3133.4093
    ## 1662       West Bank and Gaza      Asia 1977      61    1261091   3682.8315
    ## 1663       West Bank and Gaza      Asia 1982      64    1425876   4336.0321
    ## 1664       West Bank and Gaza      Asia 1987      67    1691210   5107.1974
    ## 1665       West Bank and Gaza      Asia 1992      70    2104779   6017.6548
    ## 1666       West Bank and Gaza      Asia 1997      71    2826046   7110.6676
    ## 1667       West Bank and Gaza      Asia 2002      72    3389578   4515.4876
    ## 1668       West Bank and Gaza      Asia 2007      73    4018332   3025.3498
    ## 1669              Yemen, Rep.      Asia 1952      33    4963829    781.7176
    ## 1670              Yemen, Rep.      Asia 1957      34    5498090    804.8305
    ## 1671              Yemen, Rep.      Asia 1962      35    6120081    825.6232
    ## 1672              Yemen, Rep.      Asia 1967      37    6740785    862.4421
    ## 1673              Yemen, Rep.      Asia 1972      40    7407075   1265.0470
    ## 1674              Yemen, Rep.      Asia 1977      44    8403990   1829.7652
    ## 1675              Yemen, Rep.      Asia 1982      49    9657618   1977.5570
    ## 1676              Yemen, Rep.      Asia 1987      53   11219340   1971.7415
    ## 1677              Yemen, Rep.      Asia 1992      56   13367997   1879.4967
    ## 1678              Yemen, Rep.      Asia 1997      58   15826497   2117.4845
    ## 1679              Yemen, Rep.      Asia 2002      60   18701257   2234.8208
    ## 1680              Yemen, Rep.      Asia 2007      63   22211743   2280.7699
    ## 1681                   Zambia    Africa 1952      42    2672000   1147.3888
    ## 1682                   Zambia    Africa 1957      44    3016000   1311.9568
    ## 1683                   Zambia    Africa 1962      46    3421000   1452.7258
    ## 1684                   Zambia    Africa 1967      48    3900000   1777.0773
    ## 1685                   Zambia    Africa 1972      50    4506497   1773.4983
    ## 1686                   Zambia    Africa 1977      51    5216550   1588.6883
    ## 1687                   Zambia    Africa 1982      52    6100407   1408.6786
    ## 1688                   Zambia    Africa 1987      51    7272406   1213.3151
    ## 1689                   Zambia    Africa 1992      46    8381163   1210.8846
    ## 1690                   Zambia    Africa 1997      40    9417789   1071.3538
    ## 1691                   Zambia    Africa 2002      39   10595811   1071.6139
    ## 1692                   Zambia    Africa 2007      42   11746035   1271.2116
    ## 1693                 Zimbabwe    Africa 1952      48    3080907    406.8841
    ## 1694                 Zimbabwe    Africa 1957      50    3646340    518.7643
    ## 1695                 Zimbabwe    Africa 1962      52    4277736    527.2722
    ## 1696                 Zimbabwe    Africa 1967      54    4995432    569.7951
    ## 1697                 Zimbabwe    Africa 1972      56    5861135    799.3622
    ## 1698                 Zimbabwe    Africa 1977      58    6642107    685.5877
    ## 1699                 Zimbabwe    Africa 1982      60    7636524    788.8550
    ## 1700                 Zimbabwe    Africa 1987      62    9216418    706.1573
    ## 1701                 Zimbabwe    Africa 1992      60   10704340    693.4208
    ## 1702                 Zimbabwe    Africa 1997      47   11404948    792.4500
    ## 1703                 Zimbabwe    Africa 2002      40   11926563    672.0386
    ## 1704                 Zimbabwe    Africa 2007      43   12311143    469.7093
    ##      PopInMillions
    ## 1         8.425333
    ## 2         9.240934
    ## 3        10.267083
    ## 4        11.537966
    ## 5        13.079460
    ## 6        14.880372
    ## 7        12.881816
    ## 8        13.867957
    ## 9        16.317921
    ## 10       22.227415
    ## 11       25.268405
    ## 12       31.889923
    ## 13        1.282697
    ## 14        1.476505
    ## 15        1.728137
    ## 16        1.984060
    ## 17        2.263554
    ## 18        2.509048
    ## 19        2.780097
    ## 20        3.075321
    ## 21        3.326498
    ## 22        3.428038
    ## 23        3.508512
    ## 24        3.600523
    ## 25        9.279525
    ## 26       10.270856
    ## 27       11.000948
    ## 28       12.760499
    ## 29       14.760787
    ## 30       17.152804
    ## 31       20.033753
    ## 32       23.254956
    ## 33       26.298373
    ## 34       29.072015
    ## 35       31.287142
    ## 36       33.333216
    ## 37        4.232095
    ## 38        4.561361
    ## 39        4.826015
    ## 40        5.247469
    ## 41        5.894858
    ## 42        6.162675
    ## 43        7.016384
    ## 44        7.874230
    ## 45        8.735988
    ## 46        9.875024
    ## 47       10.866106
    ## 48       12.420476
    ## 49       17.876956
    ## 50       19.610538
    ## 51       21.283783
    ## 52       22.934225
    ## 53       24.779799
    ## 54       26.983828
    ## 55       29.341374
    ## 56       31.620918
    ## 57       33.958947
    ## 58       36.203463
    ## 59       38.331121
    ## 60       40.301927
    ## 61        8.691212
    ## 62        9.712569
    ## 63       10.794968
    ## 64       11.872264
    ## 65       13.177000
    ## 66       14.074100
    ## 67       15.184200
    ## 68       16.257249
    ## 69       17.481977
    ## 70       18.565243
    ## 71       19.546792
    ## 72       20.434176
    ## 73        6.927772
    ## 74        6.965860
    ## 75        7.129864
    ## 76        7.376998
    ## 77        7.544201
    ## 78        7.568430
    ## 79        7.574613
    ## 80        7.578903
    ## 81        7.914969
    ## 82        8.069876
    ## 83        8.148312
    ## 84        8.199783
    ## 85        0.120447
    ## 86        0.138655
    ## 87        0.171863
    ## 88        0.202182
    ## 89        0.230800
    ## 90        0.297410
    ## 91        0.377967
    ## 92        0.454612
    ## 93        0.529491
    ## 94        0.598561
    ## 95        0.656397
    ## 96        0.708573
    ## 97       46.886859
    ## 98       51.365468
    ## 99       56.839289
    ## 100      62.821884
    ## 101      70.759295
    ## 102      80.428306
    ## 103      93.074406
    ## 104     103.764241
    ## 105     113.704579
    ## 106     123.315288
    ## 107     135.656790
    ## 108     150.448339
    ## 109       8.730405
    ## 110       8.989111
    ## 111       9.218400
    ## 112       9.556500
    ## 113       9.709100
    ## 114       9.821800
    ## 115       9.856303
    ## 116       9.870200
    ## 117      10.045622
    ## 118      10.199787
    ## 119      10.311970
    ## 120      10.392226
    ## 121       1.738315
    ## 122       1.925173
    ## 123       2.151895
    ## 124       2.427334
    ## 125       2.761407
    ## 126       3.168267
    ## 127       3.641603
    ## 128       4.243788
    ## 129       4.981671
    ## 130       6.066080
    ## 131       7.026113
    ## 132       8.078314
    ## 133       2.883315
    ## 134       3.211738
    ## 135       3.593918
    ## 136       4.040665
    ## 137       4.565872
    ## 138       5.079716
    ## 139       5.642224
    ## 140       6.156369
    ## 141       6.893451
    ## 142       7.693188
    ## 143       8.445134
    ## 144       9.119152
    ## 145       2.791000
    ## 146       3.076000
    ## 147       3.349000
    ## 148       3.585000
    ## 149       3.819000
    ## 150       4.086000
    ## 151       4.172693
    ## 152       4.338977
    ## 153       4.256013
    ## 154       3.607000
    ## 155       4.165416
    ## 156       4.552198
    ## 157       0.442308
    ## 158       0.474639
    ## 159       0.512764
    ## 160       0.553541
    ## 161       0.619351
    ## 162       0.781472
    ## 163       0.970347
    ## 164       1.151184
    ## 165       1.342614
    ## 166       1.536536
    ## 167       1.630347
    ## 168       1.639131
    ## 169      56.602560
    ## 170      65.551171
    ## 171      76.039390
    ## 172      88.049823
    ## 173     100.840058
    ## 174     114.313951
    ## 175     128.962939
    ## 176     142.938076
    ## 177     155.975974
    ## 178     168.546719
    ## 179     179.914212
    ## 180     190.010647
    ## 181       7.274900
    ## 182       7.651254
    ## 183       8.012946
    ## 184       8.310226
    ## 185       8.576200
    ## 186       8.797022
    ## 187       8.892098
    ## 188       8.971958
    ## 189       8.658506
    ## 190       8.066057
    ## 191       7.661799
    ## 192       7.322858
    ## 193       4.469979
    ## 194       4.713416
    ## 195       4.919632
    ## 196       5.127935
    ## 197       5.433886
    ## 198       5.889574
    ## 199       6.634596
    ## 200       7.586551
    ## 201       8.878303
    ## 202      10.352843
    ## 203      12.251209
    ## 204      14.326203
    ## 205       2.445618
    ## 206       2.667518
    ## 207       2.961915
    ## 208       3.330989
    ## 209       3.529983
    ## 210       3.834415
    ## 211       4.580410
    ## 212       5.126023
    ## 213       5.809236
    ## 214       6.121610
    ## 215       7.021078
    ## 216       8.390505
    ## 217       4.693836
    ## 218       5.322536
    ## 219       6.083619
    ## 220       6.960067
    ## 221       7.450606
    ## 222       6.978607
    ## 223       7.272485
    ## 224       8.371791
    ## 225      10.150094
    ## 226      11.782962
    ## 227      12.926707
    ## 228      14.131858
    ## 229       5.009067
    ## 230       5.359923
    ## 231       5.793633
    ## 232       6.335506
    ## 233       7.021028
    ## 234       7.959865
    ## 235       9.250831
    ## 236      10.780667
    ## 237      12.467171
    ## 238      14.195809
    ## 239      15.929988
    ## 240      17.696293
    ## 241      14.785584
    ## 242      17.010154
    ## 243      18.985849
    ## 244      20.819767
    ## 245      22.284500
    ## 246      23.796400
    ## 247      25.201900
    ## 248      26.549700
    ## 249      28.523502
    ## 250      30.305843
    ## 251      31.902268
    ## 252      33.390141
    ## 253       1.291695
    ## 254       1.392284
    ## 255       1.523478
    ## 256       1.733638
    ## 257       1.927260
    ## 258       2.167533
    ## 259       2.476971
    ## 260       2.840009
    ## 261       3.265124
    ## 262       3.696513
    ## 263       4.048013
    ## 264       4.369038
    ## 265       2.682462
    ## 266       2.894855
    ## 267       3.150417
    ## 268       3.495967
    ## 269       3.899068
    ## 270       4.388260
    ## 271       4.875118
    ## 272       5.498955
    ## 273       6.429417
    ## 274       7.562011
    ## 275       8.835739
    ## 276      10.238807
    ## 277       6.377619
    ## 278       7.048426
    ## 279       7.961258
    ## 280       8.858908
    ## 281       9.717524
    ## 282      10.599793
    ## 283      11.487112
    ## 284      12.463354
    ## 285      13.572994
    ## 286      14.599929
    ## 287      15.497046
    ## 288      16.284741
    ## 289     556.263527
    ## 290     637.408000
    ## 291     665.770000
    ## 292     754.550000
    ## 293     862.030000
    ## 294     943.455000
    ## 295    1000.281000
    ## 296    1084.035000
    ## 297    1164.970000
    ## 298    1230.075000
    ## 299    1280.400000
    ## 300    1318.683096
    ## 301      12.350771
    ## 302      14.485993
    ## 303      17.009885
    ## 304      19.764027
    ## 305      22.542890
    ## 306      25.094412
    ## 307      27.764644
    ## 308      30.964245
    ## 309      34.202721
    ## 310      37.657830
    ## 311      41.008227
    ## 312      44.227550
    ## 313       0.153936
    ## 314       0.170928
    ## 315       0.191689
    ## 316       0.217378
    ## 317       0.250027
    ## 318       0.304739
    ## 319       0.348643
    ## 320       0.395114
    ## 321       0.454429
    ## 322       0.527982
    ## 323       0.614382
    ## 324       0.710960
    ## 325      14.100005
    ## 326      15.577932
    ## 327      17.486434
    ## 328      19.941073
    ## 329      23.007669
    ## 330      26.480870
    ## 331      30.646495
    ## 332      35.481645
    ## 333      41.672143
    ## 334      47.798986
    ## 335      55.379852
    ## 336      64.606759
    ## 337       0.854885
    ## 338       0.940458
    ## 339       1.047924
    ## 340       1.179760
    ## 341       1.340458
    ## 342       1.536769
    ## 343       1.774735
    ## 344       2.064095
    ## 345       2.409073
    ## 346       2.800947
    ## 347       3.328795
    ## 348       3.800610
    ## 349       0.926317
    ## 350       1.112300
    ## 351       1.345187
    ## 352       1.588717
    ## 353       1.834796
    ## 354       2.108457
    ## 355       2.424367
    ## 356       2.799811
    ## 357       3.173216
    ## 358       3.518107
    ## 359       3.834934
    ## 360       4.133884
    ## 361       2.977019
    ## 362       3.300000
    ## 363       3.832408
    ## 364       4.744870
    ## 365       6.071696
    ## 366       7.459574
    ## 367       9.025951
    ## 368      10.761098
    ## 369      12.772596
    ## 370      14.625967
    ## 371      16.252726
    ## 372      18.013409
    ## 373       3.882229
    ## 374       3.991242
    ## 375       4.076557
    ## 376       4.174366
    ## 377       4.225310
    ## 378       4.318673
    ## 379       4.413368
    ## 380       4.484310
    ## 381       4.494013
    ## 382       4.444595
    ## 383       4.481020
    ## 384       4.493312
    ## 385       6.007797
    ## 386       6.640752
    ## 387       7.254373
    ## 388       8.139332
    ## 389       8.831348
    ## 390       9.537988
    ## 391       9.789224
    ## 392      10.239839
    ## 393      10.723260
    ## 394      10.983007
    ## 395      11.226999
    ## 396      11.416987
    ## 397       9.125183
    ## 398       9.513758
    ## 399       9.620282
    ## 400       9.835109
    ## 401       9.862158
    ## 402      10.161915
    ## 403      10.303704
    ## 404      10.311597
    ## 405      10.315702
    ## 406      10.300707
    ## 407      10.256295
    ## 408      10.228744
    ## 409       4.334000
    ## 410       4.487831
    ## 411       4.646899
    ## 412       4.838800
    ## 413       4.991596
    ## 414       5.088419
    ## 415       5.117810
    ## 416       5.127024
    ## 417       5.171393
    ## 418       5.283663
    ## 419       5.374693
    ## 420       5.468120
    ## 421       0.063149
    ## 422       0.071851
    ## 423       0.089898
    ## 424       0.127617
    ## 425       0.178848
    ## 426       0.228694
    ## 427       0.305991
    ## 428       0.311025
    ## 429       0.384156
    ## 430       0.417908
    ## 431       0.447416
    ## 432       0.496374
    ## 433       2.491346
    ## 434       2.923186
    ## 435       3.453434
    ## 436       4.049146
    ## 437       4.671329
    ## 438       5.302800
    ## 439       5.968349
    ## 440       6.655297
    ## 441       7.351181
    ## 442       7.992357
    ## 443       8.650322
    ## 444       9.319622
    ## 445       3.548753
    ## 446       4.058385
    ## 447       4.681707
    ## 448       5.432424
    ## 449       6.298651
    ## 450       7.278866
    ## 451       8.365850
    ## 452       9.545158
    ## 453      10.748394
    ## 454      11.911819
    ## 455      12.921234
    ## 456      13.755680
    ## 457      22.223309
    ## 458      25.009741
    ## 459      28.173309
    ## 460      31.681188
    ## 461      34.807417
    ## 462      38.783863
    ## 463      45.681811
    ## 464      52.799062
    ## 465      59.402198
    ## 466      66.134291
    ## 467      73.312559
    ## 468      80.264543
    ## 469       2.042865
    ## 470       2.355805
    ## 471       2.747687
    ## 472       3.232927
    ## 473       3.790903
    ## 474       4.282586
    ## 475       4.474873
    ## 476       4.842194
    ## 477       5.274649
    ## 478       5.783439
    ## 479       6.353681
    ## 480       6.939688
    ## 481       0.216964
    ## 482       0.232922
    ## 483       0.249220
    ## 484       0.259864
    ## 485       0.277603
    ## 486       0.192675
    ## 487       0.285483
    ## 488       0.341244
    ## 489       0.387838
    ## 490       0.439971
    ## 491       0.495627
    ## 492       0.551201
    ## 493       1.438760
    ## 494       1.542611
    ## 495       1.666618
    ## 496       1.820319
    ## 497       2.260187
    ## 498       2.512642
    ## 499       2.637297
    ## 500       2.915959
    ## 501       3.668440
    ## 502       4.058319
    ## 503       4.414865
    ## 504       4.906585
    ## 505      20.860941
    ## 506      22.815614
    ## 507      25.145372
    ## 508      27.860297
    ## 509      30.770372
    ## 510      34.617799
    ## 511      38.111756
    ## 512      42.999530
    ## 513      52.088559
    ## 514      59.861301
    ## 515      67.946797
    ## 516      76.511887
    ## 517       4.090500
    ## 518       4.324000
    ## 519       4.491443
    ## 520       4.605744
    ## 521       4.639657
    ## 522       4.738902
    ## 523       4.826933
    ## 524       4.931729
    ## 525       5.041039
    ## 526       5.134406
    ## 527       5.193039
    ## 528       5.238460
    ## 529      42.459667
    ## 530      44.310863
    ## 531      47.124000
    ## 532      49.569000
    ## 533      51.732000
    ## 534      53.165019
    ## 535      54.433565
    ## 536      55.630100
    ## 537      57.374179
    ## 538      58.623428
    ## 539      59.925035
    ## 540      61.083916
    ## 541       0.420702
    ## 542       0.434904
    ## 543       0.455661
    ## 544       0.489004
    ## 545       0.537977
    ## 546       0.706367
    ## 547       0.753874
    ## 548       0.880397
    ## 549       0.985739
    ## 550       1.126189
    ## 551       1.299304
    ## 552       1.454867
    ## 553       0.284320
    ## 554       0.323150
    ## 555       0.374020
    ## 556       0.439593
    ## 557       0.517101
    ## 558       0.608274
    ## 559       0.715523
    ## 560       0.848406
    ## 561       1.025384
    ## 562       1.235767
    ## 563       1.457766
    ## 564       1.688359
    ## 565      69.145952
    ## 566      71.019069
    ## 567      73.739117
    ## 568      76.368453
    ## 569      78.717088
    ## 570      78.160773
    ## 571      78.335266
    ## 572      77.718298
    ## 573      80.597764
    ## 574      82.011073
    ## 575      82.350671
    ## 576      82.400996
    ## 577       5.581001
    ## 578       6.391288
    ## 579       7.355248
    ## 580       8.490213
    ## 581       9.354120
    ## 582      10.538093
    ## 583      11.400338
    ## 584      14.168101
    ## 585      16.278738
    ## 586      18.418288
    ## 587      20.550751
    ## 588      22.873338
    ## 589       7.733250
    ## 590       8.096218
    ## 591       8.448233
    ## 592       8.716441
    ## 593       8.888628
    ## 594       9.308479
    ## 595       9.786480
    ## 596       9.974490
    ## 597      10.325429
    ## 598      10.502372
    ## 599      10.603863
    ## 600      10.706290
    ## 601       3.146381
    ## 602       3.640876
    ## 603       4.208858
    ## 604       4.690773
    ## 605       5.149581
    ## 606       5.703430
    ## 607       6.395630
    ## 608       7.326406
    ## 609       8.486949
    ## 610       9.803875
    ## 611      11.178650
    ## 612      12.572928
    ## 613       2.664249
    ## 614       2.876726
    ## 615       3.140003
    ## 616       3.451418
    ## 617       3.811387
    ## 618       4.227026
    ## 619       4.710497
    ## 620       5.650262
    ## 621       6.990574
    ## 622       8.048834
    ## 623       8.807818
    ## 624       9.947814
    ## 625       0.580653
    ## 626       0.601095
    ## 627       0.627820
    ## 628       0.601287
    ## 629       0.625361
    ## 630       0.745228
    ## 631       0.825987
    ## 632       0.927524
    ## 633       1.050938
    ## 634       1.193708
    ## 635       1.332459
    ## 636       1.472041
    ## 637       3.201488
    ## 638       3.507701
    ## 639       3.880130
    ## 640       4.318137
    ## 641       4.698301
    ## 642       4.908554
    ## 643       5.198399
    ## 644       5.756203
    ## 645       6.326682
    ## 646       6.913545
    ## 647       7.607651
    ## 648       8.502814
    ## 649       1.517453
    ## 650       1.770390
    ## 651       2.090162
    ## 652       2.500689
    ## 653       2.965146
    ## 654       3.055235
    ## 655       3.669448
    ## 656       4.372203
    ## 657       5.077347
    ## 658       5.867957
    ## 659       6.677328
    ## 660       7.483763
    ## 661       2.125900
    ## 662       2.736300
    ## 663       3.305200
    ## 664       3.722800
    ## 665       4.115700
    ## 666       4.583700
    ## 667       5.264500
    ## 668       5.584510
    ## 669       5.829696
    ## 670       6.495918
    ## 671       6.762476
    ## 672       6.980412
    ## 673       9.504000
    ## 674       9.839000
    ## 675      10.063000
    ## 676      10.223422
    ## 677      10.394091
    ## 678      10.637171
    ## 679      10.705535
    ## 680      10.612740
    ## 681      10.348684
    ## 682      10.244684
    ## 683      10.083313
    ## 684       9.956108
    ## 685       0.147962
    ## 686       0.165110
    ## 687       0.182053
    ## 688       0.198676
    ## 689       0.209275
    ## 690       0.221823
    ## 691       0.233997
    ## 692       0.244676
    ## 693       0.259012
    ## 694       0.271192
    ## 695       0.288030
    ## 696       0.301931
    ## 697     372.000000
    ## 698     409.000000
    ## 699     454.000000
    ## 700     506.000000
    ## 701     567.000000
    ## 702     634.000000
    ## 703     708.000000
    ## 704     788.000000
    ## 705     872.000000
    ## 706     959.000000
    ## 707    1034.172547
    ## 708    1110.396331
    ## 709      82.052000
    ## 710      90.124000
    ## 711      99.028000
    ## 712     109.343000
    ## 713     121.282000
    ## 714     136.725000
    ## 715     153.343000
    ## 716     169.276000
    ## 717     184.816000
    ## 718     199.278000
    ## 719     211.060000
    ## 720     223.547000
    ## 721      17.272000
    ## 722      19.792000
    ## 723      22.874000
    ## 724      26.538000
    ## 725      30.614000
    ## 726      35.480679
    ## 727      43.072751
    ## 728      51.889696
    ## 729      60.397973
    ## 730      63.327987
    ## 731      66.907826
    ## 732      69.453570
    ## 733       5.441766
    ## 734       6.248643
    ## 735       7.240260
    ## 736       8.519282
    ## 737      10.061506
    ## 738      11.882916
    ## 739      14.173318
    ## 740      16.543189
    ## 741      17.861905
    ## 742      20.775703
    ## 743      24.001816
    ## 744      27.499638
    ## 745       2.952156
    ## 746       2.878220
    ## 747       2.830000
    ## 748       2.900100
    ## 749       3.024400
    ## 750       3.271900
    ## 751       3.480000
    ## 752       3.539900
    ## 753       3.557761
    ## 754       3.667233
    ## 755       3.879155
    ## 756       4.109086
    ## 757       1.620914
    ## 758       1.944401
    ## 759       2.310904
    ## 760       2.693585
    ## 761       3.095893
    ## 762       3.495918
    ## 763       3.858421
    ## 764       4.203148
    ## 765       4.936550
    ## 766       5.531387
    ## 767       6.029529
    ## 768       6.426679
    ## 769      47.666000
    ## 770      49.182000
    ## 771      50.843200
    ## 772      52.667100
    ## 773      54.365564
    ## 774      56.059245
    ## 775      56.535636
    ## 776      56.729703
    ## 777      56.840847
    ## 778      57.479469
    ## 779      57.926999
    ## 780      58.147733
    ## 781       1.426095
    ## 782       1.535090
    ## 783       1.665128
    ## 784       1.861096
    ## 785       1.997616
    ## 786       2.156814
    ## 787       2.298309
    ## 788       2.326606
    ## 789       2.378618
    ## 790       2.531311
    ## 791       2.664659
    ## 792       2.780132
    ## 793      86.459025
    ## 794      91.563009
    ## 795      95.831757
    ## 796     100.825279
    ## 797     107.188273
    ## 798     113.872473
    ## 799     118.454974
    ## 800     122.091325
    ## 801     124.329269
    ## 802     125.956499
    ## 803     127.065841
    ## 804     127.467972
    ## 805       0.607914
    ## 806       0.746559
    ## 807       0.933559
    ## 808       1.255058
    ## 809       1.613551
    ## 810       1.937652
    ## 811       2.347031
    ## 812       2.820042
    ## 813       3.867409
    ## 814       4.526235
    ## 815       5.307470
    ## 816       6.053193
    ## 817       6.464046
    ## 818       7.454779
    ## 819       8.678557
    ## 820      10.191512
    ## 821      12.044785
    ## 822      14.500404
    ## 823      17.661452
    ## 824      21.198082
    ## 825      25.020539
    ## 826      28.263827
    ## 827      31.386842
    ## 828      35.610177
    ## 829       8.865488
    ## 830       9.411381
    ## 831      10.917494
    ## 832      12.617009
    ## 833      14.781241
    ## 834      16.325320
    ## 835      17.647518
    ## 836      19.067554
    ## 837      20.711375
    ## 838      21.585105
    ## 839      22.215365
    ## 840      23.301725
    ## 841      20.947571
    ## 842      22.611552
    ## 843      26.420307
    ## 844      30.131000
    ## 845      33.505000
    ## 846      36.436000
    ## 847      39.326000
    ## 848      41.622000
    ## 849      43.805450
    ## 850      46.173816
    ## 851      47.969150
    ## 852      49.044790
    ## 853       0.160000
    ## 854       0.212846
    ## 855       0.358266
    ## 856       0.575003
    ## 857       0.841934
    ## 858       1.140357
    ## 859       1.497494
    ## 860       1.891487
    ## 861       1.418095
    ## 862       1.765345
    ## 863       2.111561
    ## 864       2.505559
    ## 865       1.439529
    ## 866       1.647412
    ## 867       1.886848
    ## 868       2.186894
    ## 869       2.680018
    ## 870       3.115787
    ## 871       3.086876
    ## 872       3.089353
    ## 873       3.219994
    ## 874       3.430388
    ## 875       3.677780
    ## 876       3.921278
    ## 877       0.748747
    ## 878       0.813338
    ## 879       0.893143
    ## 880       0.996380
    ## 881       1.116779
    ## 882       1.251524
    ## 883       1.411807
    ## 884       1.599200
    ## 885       1.803195
    ## 886       1.982823
    ## 887       2.046772
    ## 888       2.012649
    ## 889       0.863308
    ## 890       0.975950
    ## 891       1.112796
    ## 892       1.279406
    ## 893       1.482628
    ## 894       1.703617
    ## 895       1.956875
    ## 896       2.269414
    ## 897       1.912974
    ## 898       2.200725
    ## 899       2.814651
    ## 900       3.193942
    ## 901       1.019729
    ## 902       1.201578
    ## 903       1.441863
    ## 904       1.759224
    ## 905       2.183877
    ## 906       2.721783
    ## 907       3.344074
    ## 908       3.799845
    ## 909       4.364501
    ## 910       4.759670
    ## 911       5.368585
    ## 912       6.036914
    ## 913       4.762912
    ## 914       5.181679
    ## 915       5.703324
    ## 916       6.334556
    ## 917       7.082430
    ## 918       8.007166
    ## 919       9.171477
    ## 920      10.568642
    ## 921      12.210395
    ## 922      14.165114
    ## 923      16.473477
    ## 924      19.167654
    ## 925       2.917802
    ## 926       3.221238
    ## 927       3.628608
    ## 928       4.147252
    ## 929       4.730997
    ## 930       5.637246
    ## 931       6.502825
    ## 932       7.824747
    ## 933      10.014249
    ## 934      10.419991
    ## 935      11.824495
    ## 936      13.327079
    ## 937       6.748378
    ## 938       7.739235
    ## 939       8.906385
    ## 940      10.154878
    ## 941      11.441462
    ## 942      12.845381
    ## 943      14.441916
    ## 944      16.331785
    ## 945      18.319502
    ## 946      20.476091
    ## 947      22.662365
    ## 948      24.821286
    ## 949       3.838168
    ## 950       4.241884
    ## 951       4.690372
    ## 952       5.212416
    ## 953       5.828158
    ## 954       6.491649
    ## 955       6.998256
    ## 956       7.634008
    ## 957       8.416215
    ## 958       9.384984
    ## 959      10.580176
    ## 960      12.031795
    ## 961       1.022556
    ## 962       1.076852
    ## 963       1.146757
    ## 964       1.230542
    ## 965       1.332786
    ## 966       1.456688
    ## 967       1.622136
    ## 968       1.841240
    ## 969       2.119465
    ## 970       2.444741
    ## 971       2.828858
    ## 972       3.270065
    ## 973       0.516556
    ## 974       0.609816
    ## 975       0.701016
    ## 976       0.789309
    ## 977       0.851334
    ## 978       0.913025
    ## 979       0.992040
    ## 980       1.042663
    ## 981       1.096202
    ## 982       1.149818
    ## 983       1.200206
    ## 984       1.250882
    ## 985      30.144317
    ## 986      35.015548
    ## 987      41.121485
    ## 988      47.995559
    ## 989      55.984294
    ## 990      63.759976
    ## 991      71.640904
    ## 992      80.122492
    ## 993      88.111030
    ## 994      95.895146
    ## 995     102.479927
    ## 996     108.700891
    ## 997       0.800663
    ## 998       0.882134
    ## 999       1.010280
    ## 1000      1.149500
    ## 1001      1.320500
    ## 1002      1.528000
    ## 1003      1.756032
    ## 1004      2.015133
    ## 1005      2.312802
    ## 1006      2.494803
    ## 1007      2.674234
    ## 1008      2.874127
    ## 1009      0.413834
    ## 1010      0.442829
    ## 1011      0.474528
    ## 1012      0.501035
    ## 1013      0.527678
    ## 1014      0.560073
    ## 1015      0.562548
    ## 1016      0.569473
    ## 1017      0.621621
    ## 1018      0.692651
    ## 1019      0.720230
    ## 1020      0.684736
    ## 1021      9.939217
    ## 1022     11.406350
    ## 1023     13.056604
    ## 1024     14.770296
    ## 1025     16.660670
    ## 1026     18.396941
    ## 1027     20.198730
    ## 1028     22.987397
    ## 1029     25.798239
    ## 1030     28.529501
    ## 1031     31.167783
    ## 1032     33.757175
    ## 1033      6.446316
    ## 1034      7.038035
    ## 1035      7.788944
    ## 1036      8.680909
    ## 1037      9.809596
    ## 1038     11.127868
    ## 1039     12.587223
    ## 1040     12.891952
    ## 1041     13.160731
    ## 1042     16.603334
    ## 1043     18.473780
    ## 1044     19.951656
    ## 1045     20.092996
    ## 1046     21.731844
    ## 1047     23.634436
    ## 1048     25.870271
    ## 1049     28.466390
    ## 1050     31.528087
    ## 1051     34.680442
    ## 1052     38.028578
    ## 1053     40.546538
    ## 1054     43.247867
    ## 1055     45.598081
    ## 1056     47.761980
    ## 1057      0.485831
    ## 1058      0.548080
    ## 1059      0.621392
    ## 1060      0.706640
    ## 1061      0.821782
    ## 1062      0.977026
    ## 1063      1.099010
    ## 1064      1.278184
    ## 1065      1.554253
    ## 1066      1.774766
    ## 1067      1.972153
    ## 1068      2.055080
    ## 1069      9.182536
    ## 1070      9.682338
    ## 1071     10.332057
    ## 1072     11.261690
    ## 1073     12.412593
    ## 1074     13.933198
    ## 1075     15.796314
    ## 1076     17.917180
    ## 1077     20.326209
    ## 1078     23.001113
    ## 1079     25.873917
    ## 1080     28.901790
    ## 1081     10.381988
    ## 1082     11.026383
    ## 1083     11.805689
    ## 1084     12.596822
    ## 1085     13.329874
    ## 1086     13.852989
    ## 1087     14.310401
    ## 1088     14.665278
    ## 1089     15.174244
    ## 1090     15.604464
    ## 1091     16.122830
    ## 1092     16.570613
    ## 1093      1.994794
    ## 1094      2.229407
    ## 1095      2.488550
    ## 1096      2.728150
    ## 1097      2.929100
    ## 1098      3.164900
    ## 1099      3.210650
    ## 1100      3.317166
    ## 1101      3.437674
    ## 1102      3.676187
    ## 1103      3.908037
    ## 1104      4.115771
    ## 1105      1.165790
    ## 1106      1.358828
    ## 1107      1.590597
    ## 1108      1.865490
    ## 1109      2.182908
    ## 1110      2.554598
    ## 1111      2.979423
    ## 1112      3.344353
    ## 1113      4.017939
    ## 1114      4.609572
    ## 1115      5.146848
    ## 1116      5.675356
    ## 1117      3.379468
    ## 1118      3.692184
    ## 1119      4.076008
    ## 1120      4.534062
    ## 1121      5.060262
    ## 1122      5.682086
    ## 1123      6.437188
    ## 1124      7.332638
    ## 1125      8.392818
    ## 1126      9.666252
    ## 1127     11.140655
    ## 1128     12.894865
    ## 1129     33.119096
    ## 1130     37.173340
    ## 1131     41.871351
    ## 1132     47.287752
    ## 1133     53.740085
    ## 1134     62.209173
    ## 1135     73.039376
    ## 1136     81.551520
    ## 1137     93.364244
    ## 1138    106.207839
    ## 1139    119.901274
    ## 1140    135.031164
    ## 1141      3.327728
    ## 1142      3.491938
    ## 1143      3.638919
    ## 1144      3.786019
    ## 1145      3.933004
    ## 1146      4.043205
    ## 1147      4.114787
    ## 1148      4.186147
    ## 1149      4.286357
    ## 1150      4.405672
    ## 1151      4.535591
    ## 1152      4.627926
    ## 1153      0.507833
    ## 1154      0.561977
    ## 1155      0.628164
    ## 1156      0.714775
    ## 1157      0.829050
    ## 1158      1.004533
    ## 1159      1.301048
    ## 1160      1.593882
    ## 1161      1.915208
    ## 1162      2.283635
    ## 1163      2.713462
    ## 1164      3.204897
    ## 1165     41.346560
    ## 1166     46.679944
    ## 1167     53.100671
    ## 1168     60.641899
    ## 1169     69.325921
    ## 1170     78.152686
    ## 1171     91.462088
    ## 1172    105.186881
    ## 1173    120.065004
    ## 1174    135.564834
    ## 1175    153.403524
    ## 1176    169.270617
    ## 1177      0.940080
    ## 1178      1.063506
    ## 1179      1.215725
    ## 1180      1.405486
    ## 1181      1.616384
    ## 1182      1.839782
    ## 1183      2.036305
    ## 1184      2.253639
    ## 1185      2.484997
    ## 1186      2.734531
    ## 1187      2.990875
    ## 1188      3.242173
    ## 1189      1.555876
    ## 1190      1.770902
    ## 1191      2.009813
    ## 1192      2.287985
    ## 1193      2.614104
    ## 1194      2.984494
    ## 1195      3.366439
    ## 1196      3.886512
    ## 1197      4.483945
    ## 1198      5.154123
    ## 1199      5.884491
    ## 1200      6.667147
    ## 1201      8.025700
    ## 1202      9.146100
    ## 1203     10.516500
    ## 1204     12.132200
    ## 1205     13.954700
    ## 1206     15.990099
    ## 1207     18.125129
    ## 1208     20.195924
    ## 1209     22.430449
    ## 1210     24.748122
    ## 1211     26.769436
    ## 1212     28.674757
    ## 1213     22.438691
    ## 1214     26.072194
    ## 1215     30.325264
    ## 1216     35.356600
    ## 1217     40.850141
    ## 1218     46.850962
    ## 1219     53.456774
    ## 1220     60.017788
    ## 1221     67.185766
    ## 1222     75.012988
    ## 1223     82.995088
    ## 1224     91.077287
    ## 1225     25.730551
    ## 1226     28.235346
    ## 1227     30.329617
    ## 1228     31.785378
    ## 1229     33.039545
    ## 1230     34.621254
    ## 1231     36.227381
    ## 1232     37.740710
    ## 1233     38.370697
    ## 1234     38.654957
    ## 1235     38.625976
    ## 1236     38.518241
    ## 1237      8.526050
    ## 1238      8.817650
    ## 1239      9.019800
    ## 1240      9.103000
    ## 1241      8.970450
    ## 1242      9.662600
    ## 1243      9.859650
    ## 1244      9.915289
    ## 1245      9.927680
    ## 1246     10.156415
    ## 1247     10.433867
    ## 1248     10.642836
    ## 1249      2.227000
    ## 1250      2.260000
    ## 1251      2.448046
    ## 1252      2.648961
    ## 1253      2.847132
    ## 1254      3.080828
    ## 1255      3.279001
    ## 1256      3.444468
    ## 1257      3.585176
    ## 1258      3.759430
    ## 1259      3.859606
    ## 1260      3.942491
    ## 1261      0.257700
    ## 1262      0.308700
    ## 1263      0.358900
    ## 1264      0.414024
    ## 1265      0.461633
    ## 1266      0.492095
    ## 1267      0.517810
    ## 1268      0.562035
    ## 1269      0.622191
    ## 1270      0.684810
    ## 1271      0.743981
    ## 1272      0.798094
    ## 1273     16.630000
    ## 1274     17.829327
    ## 1275     18.680721
    ## 1276     19.284814
    ## 1277     20.662648
    ## 1278     21.658597
    ## 1279     22.356726
    ## 1280     22.686371
    ## 1281     22.797027
    ## 1282     22.562458
    ## 1283     22.404337
    ## 1284     22.276056
    ## 1285      2.534927
    ## 1286      2.822082
    ## 1287      3.051242
    ## 1288      3.451079
    ## 1289      3.992121
    ## 1290      4.657072
    ## 1291      5.507565
    ## 1292      6.349365
    ## 1293      7.290203
    ## 1294      7.212583
    ## 1295      7.852401
    ## 1296      8.860588
    ## 1297      0.060011
    ## 1298      0.061325
    ## 1299      0.065345
    ## 1300      0.070787
    ## 1301      0.076595
    ## 1302      0.086796
    ## 1303      0.098593
    ## 1304      0.110812
    ## 1305      0.125911
    ## 1306      0.145608
    ## 1307      0.170372
    ## 1308      0.199579
    ## 1309      4.005677
    ## 1310      4.419650
    ## 1311      4.943029
    ## 1312      5.618198
    ## 1313      6.472756
    ## 1314      8.128505
    ## 1315     11.254672
    ## 1316     14.619745
    ## 1317     16.945857
    ## 1318     21.229759
    ## 1319     24.501530
    ## 1320     27.601038
    ## 1321      2.755589
    ## 1322      3.054547
    ## 1323      3.430243
    ## 1324      3.965841
    ## 1325      4.588696
    ## 1326      5.260855
    ## 1327      6.147783
    ## 1328      7.171347
    ## 1329      8.307920
    ## 1330      9.535314
    ## 1331     10.870037
    ## 1332     12.267493
    ## 1333      6.860147
    ## 1334      7.271135
    ## 1335      7.616060
    ## 1336      7.971222
    ## 1337      8.313288
    ## 1338      8.686367
    ## 1339      9.032824
    ## 1340      9.230783
    ## 1341      9.826397
    ## 1342     10.336594
    ## 1343     10.111559
    ## 1344     10.150265
    ## 1345      2.143249
    ## 1346      2.295678
    ## 1347      2.467895
    ## 1348      2.662190
    ## 1349      2.879013
    ## 1350      3.140897
    ## 1351      3.464522
    ## 1352      3.868905
    ## 1353      4.260884
    ## 1354      4.578212
    ## 1355      5.359092
    ## 1356      6.144562
    ## 1357      1.127000
    ## 1358      1.445929
    ## 1359      1.750200
    ## 1360      1.977600
    ## 1361      2.152400
    ## 1362      2.325300
    ## 1363      2.651869
    ## 1364      2.794552
    ## 1365      3.235865
    ## 1366      3.802309
    ## 1367      4.197776
    ## 1368      4.553009
    ## 1369      3.558137
    ## 1370      3.844277
    ## 1371      4.237384
    ## 1372      4.442238
    ## 1373      4.593433
    ## 1374      4.827803
    ## 1375      5.048043
    ## 1376      5.199318
    ## 1377      5.302888
    ## 1378      5.383010
    ## 1379      5.410052
    ## 1380      5.447502
    ## 1381      1.489518
    ## 1382      1.533070
    ## 1383      1.582962
    ## 1384      1.646912
    ## 1385      1.694510
    ## 1386      1.746919
    ## 1387      1.861252
    ## 1388      1.945870
    ## 1389      1.999210
    ## 1390      2.011612
    ## 1391      2.011497
    ## 1392      2.009245
    ## 1393      2.526994
    ## 1394      2.780415
    ## 1395      3.080153
    ## 1396      3.428839
    ## 1397      3.840161
    ## 1398      4.353666
    ## 1399      5.828892
    ## 1400      6.921858
    ## 1401      6.099799
    ## 1402      6.633514
    ## 1403      7.753310
    ## 1404      9.118773
    ## 1405     14.264935
    ## 1406     16.151549
    ## 1407     18.356657
    ## 1408     20.997321
    ## 1409     23.935810
    ## 1410     27.129932
    ## 1411     31.140029
    ## 1412     35.933379
    ## 1413     39.964159
    ## 1414     42.835005
    ## 1415     44.433622
    ## 1416     43.997828
    ## 1417     28.549870
    ## 1418     29.841614
    ## 1419     31.158061
    ## 1420     32.850275
    ## 1421     34.513161
    ## 1422     36.439000
    ## 1423     37.983310
    ## 1424     38.880702
    ## 1425     39.549438
    ## 1426     39.855442
    ## 1427     40.152517
    ## 1428     40.448191
    ## 1429      7.982342
    ## 1430      9.128546
    ## 1431     10.421936
    ## 1432     11.737396
    ## 1433     13.016733
    ## 1434     14.116836
    ## 1435     15.410151
    ## 1436     16.495304
    ## 1437     17.587060
    ## 1438     18.698655
    ## 1439     19.576783
    ## 1440     20.378239
    ## 1441      8.504667
    ## 1442      9.753392
    ## 1443     11.183227
    ## 1444     12.716129
    ## 1445     14.597019
    ## 1446     17.104986
    ## 1447     20.367053
    ## 1448     24.725960
    ## 1449     28.227588
    ## 1450     32.160729
    ## 1451     37.090298
    ## 1452     42.292929
    ## 1453      0.290243
    ## 1454      0.326741
    ## 1455      0.370006
    ## 1456      0.420690
    ## 1457      0.480105
    ## 1458      0.551425
    ## 1459      0.649901
    ## 1460      0.779348
    ## 1461      0.962344
    ## 1462      1.054486
    ## 1463      1.130269
    ## 1464      1.133066
    ## 1465      7.124673
    ## 1466      7.363802
    ## 1467      7.561588
    ## 1468      7.867931
    ## 1469      8.122293
    ## 1470      8.251648
    ## 1471      8.325260
    ## 1472      8.421403
    ## 1473      8.718867
    ## 1474      8.897619
    ## 1475      8.954175
    ## 1476      9.031088
    ## 1477      4.815000
    ## 1478      5.126000
    ## 1479      5.666000
    ## 1480      6.063000
    ## 1481      6.401400
    ## 1482      6.316424
    ## 1483      6.468126
    ## 1484      6.649942
    ## 1485      6.995447
    ## 1486      7.193761
    ## 1487      7.361757
    ## 1488      7.554661
    ## 1489      3.661549
    ## 1490      4.149908
    ## 1491      4.834621
    ## 1492      5.680812
    ## 1493      6.701172
    ## 1494      7.932503
    ## 1495      9.410494
    ## 1496     11.242847
    ## 1497     13.219062
    ## 1498     15.081016
    ## 1499     17.155814
    ## 1500     19.314747
    ## 1501      8.550362
    ## 1502     10.164215
    ## 1503     11.918938
    ## 1504     13.648692
    ## 1505     15.226039
    ## 1506     16.785196
    ## 1507     18.501390
    ## 1508     19.757799
    ## 1509     20.686918
    ## 1510     21.628605
    ## 1511     22.454239
    ## 1512     23.174294
    ## 1513      8.322925
    ## 1514      9.452826
    ## 1515     10.863958
    ## 1516     12.607312
    ## 1517     14.706593
    ## 1518     17.129565
    ## 1519     19.844382
    ## 1520     23.040630
    ## 1521     26.605473
    ## 1522     30.686889
    ## 1523     34.593779
    ## 1524     38.139640
    ## 1525     21.289402
    ## 1526     25.041917
    ## 1527     29.263397
    ## 1528     34.024249
    ## 1529     39.276153
    ## 1530     44.148285
    ## 1531     48.827160
    ## 1532     52.910342
    ## 1533     56.667095
    ## 1534     60.216677
    ## 1535     62.806748
    ## 1536     65.068149
    ## 1537      1.219113
    ## 1538      1.357445
    ## 1539      1.528098
    ## 1540      1.735550
    ## 1541      2.056351
    ## 1542      2.308582
    ## 1543      2.644765
    ## 1544      3.154264
    ## 1545      3.747553
    ## 1546      4.320890
    ## 1547      4.977378
    ## 1548      5.701579
    ## 1549      0.662850
    ## 1550      0.764900
    ## 1551      0.887498
    ## 1552      0.960155
    ## 1553      0.975199
    ## 1554      1.039009
    ## 1555      1.116479
    ## 1556      1.191336
    ## 1557      1.183669
    ## 1558      1.138101
    ## 1559      1.101832
    ## 1560      1.056608
    ## 1561      3.647735
    ## 1562      3.950849
    ## 1563      4.286552
    ## 1564      4.786986
    ## 1565      5.303507
    ## 1566      6.005061
    ## 1567      6.734098
    ## 1568      7.724976
    ## 1569      8.523077
    ## 1570      9.231669
    ## 1571      9.770575
    ## 1572     10.276158
    ## 1573     22.235677
    ## 1574     25.670939
    ## 1575     29.788695
    ## 1576     33.411317
    ## 1577     37.492953
    ## 1578     42.404033
    ## 1579     47.328791
    ## 1580     52.881328
    ## 1581     58.179144
    ## 1582     63.047647
    ## 1583     67.308928
    ## 1584     71.158647
    ## 1585      5.824797
    ## 1586      6.675501
    ## 1587      7.688797
    ## 1588      8.900294
    ## 1589     10.190285
    ## 1590     11.457758
    ## 1591     12.939400
    ## 1592     15.283050
    ## 1593     18.252190
    ## 1594     21.210254
    ## 1595     24.739869
    ## 1596     29.170398
    ## 1597     50.430000
    ## 1598     51.430000
    ## 1599     53.292000
    ## 1600     54.959000
    ## 1601     56.079000
    ## 1602     56.179000
    ## 1603     56.339704
    ## 1604     56.981620
    ## 1605     57.866349
    ## 1606     58.808266
    ## 1607     59.912431
    ## 1608     60.776238
    ## 1609    157.553000
    ## 1610    171.984000
    ## 1611    186.538000
    ## 1612    198.712000
    ## 1613    209.896000
    ## 1614    220.239000
    ## 1615    232.187835
    ## 1616    242.803533
    ## 1617    256.894189
    ## 1618    272.911760
    ## 1619    287.675526
    ## 1620    301.139947
    ## 1621      2.252965
    ## 1622      2.424959
    ## 1623      2.598466
    ## 1624      2.748579
    ## 1625      2.829526
    ## 1626      2.873520
    ## 1627      2.953997
    ## 1628      3.045153
    ## 1629      3.149262
    ## 1630      3.262838
    ## 1631      3.363085
    ## 1632      3.447496
    ## 1633      5.439568
    ## 1634      6.702668
    ## 1635      8.143375
    ## 1636      9.709552
    ## 1637     11.515649
    ## 1638     13.503563
    ## 1639     15.620766
    ## 1640     17.910182
    ## 1641     20.265563
    ## 1642     22.374398
    ## 1643     24.287670
    ## 1644     26.084662
    ## 1645     26.246839
    ## 1646     28.998543
    ## 1647     33.796140
    ## 1648     39.463910
    ## 1649     44.655014
    ## 1650     50.533506
    ## 1651     56.142181
    ## 1652     62.826491
    ## 1653     69.940728
    ## 1654     76.048996
    ## 1655     80.908147
    ## 1656     85.262356
    ## 1657      1.030585
    ## 1658      1.070439
    ## 1659      1.133134
    ## 1660      1.142636
    ## 1661      1.089572
    ## 1662      1.261091
    ## 1663      1.425876
    ## 1664      1.691210
    ## 1665      2.104779
    ## 1666      2.826046
    ## 1667      3.389578
    ## 1668      4.018332
    ## 1669      4.963829
    ## 1670      5.498090
    ## 1671      6.120081
    ## 1672      6.740785
    ## 1673      7.407075
    ## 1674      8.403990
    ## 1675      9.657618
    ## 1676     11.219340
    ## 1677     13.367997
    ## 1678     15.826497
    ## 1679     18.701257
    ## 1680     22.211743
    ## 1681      2.672000
    ## 1682      3.016000
    ## 1683      3.421000
    ## 1684      3.900000
    ## 1685      4.506497
    ## 1686      5.216550
    ## 1687      6.100407
    ## 1688      7.272406
    ## 1689      8.381163
    ## 1690      9.417789
    ## 1691     10.595811
    ## 1692     11.746035
    ## 1693      3.080907
    ## 1694      3.646340
    ## 1695      4.277736
    ## 1696      4.995432
    ## 1697      5.861135
    ## 1698      6.642107
    ## 1699      7.636524
    ## 1700      9.216418
    ## 1701     10.704340
    ## 1702     11.404948
    ## 1703     11.926563
    ## 1704     12.311143

``` r
sort(countries)
sort(countries,decreasing = TRUE)
```

``` r
leastPop <- gapminder[order(gapminder$pop),]
head(leastPop)
```

    ##                    country continent year lifeExp   pop gdpPercap
    ## 1297 Sao Tome and Principe    Africa 1952  46.471 60011  879.5836
    ## 1298 Sao Tome and Principe    Africa 1957  48.945 61325  860.7369
    ## 421               Djibouti    Africa 1952  34.812 63149 2669.5295
    ## 1299 Sao Tome and Principe    Africa 1962  51.893 65345 1071.5511
    ## 1300 Sao Tome and Principe    Africa 1967  54.425 70787 1384.8406
    ## 422               Djibouti    Africa 1957  37.328 71851 2864.9691

``` r
gapminder[order(gapminder$year, gapminder$country),]
```

    ##           country continent year lifeExp     pop gdpPercap
    ## 1     Afghanistan      Asia 1952  28.801 8425333  779.4453
    ## 553        Gambia    Africa 1952  30.000  284320  485.2307
    ## 37         Angola    Africa 1952  30.015 4232095 3520.6103
    ## 1345 Sierra Leone    Africa 1952  30.331 2143249  879.7877
    ## 1033   Mozambique    Africa 1952  31.286 6446316  468.5260
    ## 193  Burkina Faso    Africa 1952  31.975 4469979  543.2552

``` r
byWealth <- gapminder[order(gapminder$gdpPercap,decreasing = TRUE),]
head(byWealth)
```

    ##     country continent year lifeExp     pop gdpPercap
    ## 854  Kuwait      Asia 1957  58.033  212846 113523.13
    ## 857  Kuwait      Asia 1972  67.712  841934 109347.87
    ## 853  Kuwait      Asia 1952  55.565  160000 108382.35
    ## 855  Kuwait      Asia 1962  60.470  358266  95458.11
    ## 856  Kuwait      Asia 1967  64.624  575003  80894.88
    ## 858  Kuwait      Asia 1977  69.343 1140357  59265.48

``` r
write.csv(byWealth, file="dataOrderedByWealth.csv")
```

### 4.6 基礎繪圖與統計檢定

![](Word_to_RMarkdown_Practice_files/figure-gfm/unnamed-chunk-57-1.png)<!-- -->

``` r
hist(gapminder$lifeExp)
```

![](Word_to_RMarkdown_Practice_files/figure-gfm/unnamed-chunk-58-1.png)<!-- -->

``` r
plot(gapminder$pop,gapminder$lifeExp)
```

![](Word_to_RMarkdown_Practice_files/figure-gfm/unnamed-chunk-59-1.png)<!-- -->

``` r
barplot(table(gapminder$continent))
```

![](Word_to_RMarkdown_Practice_files/figure-gfm/unnamed-chunk-60-1.png)<!-- -->

``` r
boxplot(gapminder$gdpPercap ~ gapminder$continent)
```

![](Word_to_RMarkdown_Practice_files/figure-gfm/unnamed-chunk-61-1.png)<!-- -->

![](Word_to_RMarkdown_Practice_files/figure-gfm/unnamed-chunk-62-1.png)<!-- -->

``` r
plot(gapminder$pop,gapminder$lifeExp,pch=16, col="red",ylab="Life Expectancy", xlab="Population",main="Life Expectancy trend with population")
```

![](Word_to_RMarkdown_Practice_files/figure-gfm/unnamed-chunk-63-1.png)<!-- -->

``` r
boxplot(gapminder$gdpPercap ~ gapminder$continent, col=c("red","orange","green","blue","purple"), main="GDP per-continent", xlab="Continent", ylab="GDP")
```

![](Word_to_RMarkdown_Practice_files/figure-gfm/unnamed-chunk-64-1.png)<!-- -->

``` r
pdf("myLittlePlot.pdf")
barplot(table(gapminder$continent))
dev.off()
```

    ## png 
    ##   2

``` r
euroData <- gapminder[gapminder$continent == "Europe" & gapminder$year == 2002,]
dim(euroData)
```

    ## [1] 30  6

``` r
afrData <- gapminder[gapminder$continent == "Africa" & gapminder$year == 2002,]
dim(afrData)
```

    ## [1] 52  6

``` r
plot(euroData$pop, euroData$lifeExp,col="red", pch=16, xlab="Population", ylab="Life Expectancy")
```

![](Word_to_RMarkdown_Practice_files/figure-gfm/unnamed-chunk-68-1.png)<!-- -->

``` r
points(afrData$pop, afrData$lifeExp,col="blue",pch=16)
```

![](Word_to_RMarkdown_Practice_files/figure-gfm/unnamed-chunk-70-1.png)<!-- -->

``` r
nrow(afrData)
```

    ## [1] 52

``` r
plot(euroData$pop, euroData$lifeExp,col="red", pch=16, xlab="Population", ylab="Life Expectancy", xlim=c(0,8e7),ylim=c(30,90))
points(afrData$pop, afrData$lifeExp,col="blue",pch=16)
```

![](Word_to_RMarkdown_Practice_files/figure-gfm/unnamed-chunk-72-1.png)<!-- -->

``` r
library(RColorBrewer)
display.brewer.all(colorblindFriendly = TRUE)
```

![](Word_to_RMarkdown_Practice_files/figure-gfm/unnamed-chunk-73-1.png)<!-- -->

``` r
boxplot(gapminder$gdpPercap ~ gapminder$continent,col=brewer.pal(5,"Set2"), main="GDP per-continent", xlab="Continent", ylab="GDP")
```

![](Word_to_RMarkdown_Practice_files/figure-gfm/unnamed-chunk-74-1.png)<!-- -->

``` r
subset_afr_eur <- gapminder[gapminder$continent %in% c("Europe", "Africa") & gapminder$year == 2002,]
mycol <- rep("red",nrow(subset_afr_eur))
plot(subset_afr_eur$pop, subset_afr_eur$lifeExp, col=mycol, pch=16)
```

![](Word_to_RMarkdown_Practice_files/figure-gfm/unnamed-chunk-75-1.png)<!-- -->

``` r
mycol[which(subset_afr_eur$continent == "Africa")] <- "blue"
plot(subset_afr_eur$pop, subset_afr_eur$lifeExp, col=mycol, pch=16, xlab="Population", ylab="Life Expenctancy")
```

![](Word_to_RMarkdown_Practice_files/figure-gfm/unnamed-chunk-76-1.png)<!-- -->

``` r
par(mfrow=c(1,2))
plot(euroData$pop, euroData$lifeExp,col="red", pch=16, xlab="Population", ylab="Life Expectancy", main="European Countries", xlim=c(0,8e7),ylim=c(30,90))
plot(afrData$pop, afrData$lifeExp,col="blue", pch=16, xlab="Population", ylab="Life Expectancy", main="African Countries", xlim=c(0,8e7),ylim=c(30,90))
```

![](Word_to_RMarkdown_Practice_files/figure-gfm/unnamed-chunk-77-1.png)<!-- -->

``` r
boxplot(gapminder$lifeExp ~ gapminder$continent)
```

![](Word_to_RMarkdown_Practice_files/figure-gfm/unnamed-chunk-78-1.png)<!-- -->

``` r
t.test(euroData$lifeExp,afrData$lifeExp)
```

    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  euroData$lifeExp and afrData$lifeExp
    ## t = 16.318, df = 65.751, p-value < 2.2e-16
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  20.51515 26.23558
    ## sample estimates:
    ## mean of x mean of y 
    ##  76.70060  53.32523

``` r
plot(euroData$gdpPercap,euroData$lifeExp)
```

![](Word_to_RMarkdown_Practice_files/figure-gfm/unnamed-chunk-80-1.png)<!-- -->

``` r
cor(euroData$gdpPercap,euroData$lifeExp)
```

    ## [1] 0.8545089

``` r
cor(euroData$gdpPercap,euroData$lifeExp)^2
```

    ## [1] 0.7301854

``` r
model <- lm(euroData$lifeExp~euroData$gdpPercap)
plot(euroData$gdpPercap,euroData$lifeExp)
abline(model)
```

![](Word_to_RMarkdown_Practice_files/figure-gfm/unnamed-chunk-82-1.png)<!-- -->

``` r
model$coefficients
```

    ##        (Intercept) euroData$gdpPercap 
    ##       7.185885e+01       2.230016e-04

## 5. 預期輸出

當 R 程式成功執行後，預期在報告中看到：

- 一張比較五個基因在 Control 與 Treatment 組平均表現量的長條圖。
- 一張包含 `Gene`、`Group`、`Mean_Expression` 與 `SD` 欄位的摘要表格。
- 程式碼執行結果與必要的文字說明。

> **檢查結果說明**：由於第 4
> 節原始程式碼未撰寫上述基因表現資料的載入、統計摘要與長條圖繪製指令（且需具備
> `gapminder.csv` 檔案與 `RColorBrewer`、`rmarkdown`、`knitr`
> 套件），目前直接執行尚無法產出上述基因長條圖與摘要表格。
