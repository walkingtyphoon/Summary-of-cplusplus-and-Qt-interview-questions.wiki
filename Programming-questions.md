# 使用STL库实现计算两个大整数的乘积

```c++
#include <iostream>
#include <vector>
#include <string>

using std::string;
using std::vector;
using std::cout;
using std::endl;
using namespace std::literals::string_literals;

/**.
 * 计算两个特别大的数字之和
 * @param oneNumber 第一个数字
 * @param twoNumber 第二个数字
 * @return 计算的结果
 */
[[nodiscard]] auto countTwoBigNumber(const string& oneNumber, const string& twoNumber) noexcept {
    // 获取两个字符串的长度
    const auto oneNumberLength{oneNumber.size()};
    const auto twoNumberLength{twoNumber.size()};
    // 计算容器的大小
    const auto vectorSize{oneNumberLength + twoNumberLength};
    // 设置一个存储结果的容器,因为计算的结果可能大约等于两个数字的长度,然后将所有元素初始化为0
    vector resultVector(vectorSize, 0);

    int currentNumberSum{0};
    // 设置计算的和
    int sum{0};
    // 从后到前逐位遍历数字
    for (int i = oneNumberLength - 1; i >= 0; --i) {
        for (int j = twoNumberLength - 1; j >= 0; --j) {
            // 计算两位是数字的成绩
            currentNumberSum = (oneNumber.at(i) - '0') * (twoNumber.at(j) - '0');
            // 计算临时元素和容器中计算的结果
            sum = currentNumberSum + resultVector.at(i + j + 1);
            // 处理进位数字的信息
            resultVector.at(i + j) += sum / 10;
            // 处理个位数字的信息
            resultVector.at(i + j + 1) = sum % 10;
        }
    }
    // 设置一个结果字符串
    string resultString;
    // 遍历所有元素
    for (const auto& item : resultVector) {
        // 如果向量容器不为空,而且当前位置不是0
        if (!(resultVector.empty() && item == 0)) {
            resultString += std::to_string(item + '0');
        }
    }
    return resultVector.empty() ? "0"s : resultString;
}

/**.
 * 主函数
 * @return 错误码
 */
int main() {
    const auto oneNumber = "123456789012345678901234567890"s;
    const auto twoNumber = "987654321098765432109876543210"s;

    const auto sum = countTwoBigNumber(oneNumber, twoNumber);

    std::cout << sum << std::endl;

    return 0;
}
```

