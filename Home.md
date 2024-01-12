# Welcome to the R-basic wiki!
## 01. Quy trình phân tích dữ liệu 

**`Bất thường → mục tiêu phân tích= thông điệp muốn truyền tải → biến số cần thiết → phương pháp thống kê → xác định lệnh / hàm trong R`**

**Bất thường:**

- xem xét số tối đa và tối thiểu trong một biến
- tính hợp lý - validity
- tính nhất quán - consistency
- lẫn lộn biến

**Mục tiêu: → `đòi hỏi thời gian suy nghĩ`**

- Mô tả hay kiểm định giả thuyết
- Muốn độc giả lĩnh hội cái thông điệp nào
- Phác họa bảng số liệu và biểu đồ muốn có

**Xác định biến số:**

- Biến số liên quan tới mục tiêu
- Biến liên tục - contimous hay phân nhóm - categorical

**Phương pháp phân tích thống kê**

- Tùy thuộc vào mục tiêp và biến số
- Mô tả: mean, standard deviation, median, proportion
- Tương quan: regression models
- So sánh 2 nhóm:
    - Biến liên tục: t-test, wilcoxon’s rank test, permutation …
    - Biến phân nhóm: chi-squared test, binomial test

**Xác định hàm / lệnh trong R:**

- Chỉ cần một số hàm/ lệnh căn bản
- Hàm có thể tìm trong các package
- Mỗi phương pháp phân tích = nhiều hàm khác nhau qua nhiều gói khác
- Có khi chỉ cần 1 lệnh từ một package
## 02. Làm quen với R
```R
original.sample = c(3.12, 0.00, 1.57, 19.67, 0.22, 2.20)
n = length(original.sample)
B = 10000 
median = numeric(B)

for (i in 1:B){
  bs = sample(original.sample, n, replace=T)
  median[i] = median(bs)
}
hist(median, breaks = 20, col = "skyblue", main = "Histogram of Medians", font.main = 2)

quantile(median, probs = c(0.025, 0.50, 0.975))

#dùng package boot và simpleboot
library(boot)
library(simpleboot)
original.sample  = c(3.12, 0.00, 1.57, 19.67, 0.22, 2.20)
b = one.boot(original.sample, median, R = 10000)
boot.ci(b)
print(boot.ci(b))
hist(b, breaks=20)
```
### Data frame
```R
id = c(1:10)
name = c("Anna", "Ben", "Chloe", "David", "Emily", "Felix", "Grace", "Henry", "Ivy", "Jack")
x = sample(10:100, 10, replace =TRUE)
data = data.frame(id, name, x)

> data
   id  name   x
1   1  Anna  19
2   2   Ben  55
3   3 Chloe  79
4   4 David  60
5   5 Emily 100
6   6 Felix  89
7   7 Grace  99
8   8 Henry  39
9   9   Ivy  70
10 10  Jack  72
```
**Truy cập phần tử trong data frame - element**
```R
> data[,1]
 [1]  1  2  3  4  5  6  7  8  9 10
#phần đầu tiên = đề cập tới row, phần thứ 2 = 1 đề cập tới cột
#biến đầu tiên trong dataframe
> data[1:5,2]
[1] "Anna"  "Ben"   "Chloe" "David" "Emily"

data[row, column] -> element 
```
