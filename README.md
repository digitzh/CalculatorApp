# 计算器应用 (Calculator App)

一个使用 Kotlin 和 Jetpack Compose 开发的 Android 计算器应用。

参考链接：[How to Build a Calculator with Jetpack Compose - Android Studio Tutorial](https://www.youtube.com/watch?v=-aTcFJWxEQA)

## 功能特性

- ✅ 基本四则运算（加、减、乘、除）
- ✅ 清除功能（AC）
- ✅ 删除功能（Del）
- ✅ 小数点支持
- ✅ 现代化 Material3 UI 设计

## 技术栈

- **语言**: Kotlin
- **UI 框架**: Jetpack Compose
- **架构**: MVVM (ViewModel)
- **设计系统**: Material3
- **最低 SDK**: 24 (Android 7)
- **目标 SDK**: 36 (Android 16)
- **构建系统**: Gradle 8.13

## 开发环境

- Android Studio: Otter | 2025.2.1
- JDK 11 或更高版本
- Android SDK 24 或更高版本

## 如何运行

1. 克隆或下载项目
2. 使用 Android Studio 打开项目
3. 等待 Gradle 同步完成
4. 连接 Android 设备或启动模拟器
5. 点击运行按钮或使用快捷键 `Shift + F10`

## 项目结构

```
app/src/main/java/com/example/calculatorapp/
├── MainActivity.kt          # 主活动
├── Calculator.kt            # 计算器 UI 组件
├── CalculatorButton.kt      # 按钮组件
├── CalculatorViewModel.kt   # 视图模型
├── CalculatorState.kt       # 状态数据类
├── CalculatorAction.kt      # 操作密封类
└── CalculatorOperation.kt   # 运算操作枚举
```
