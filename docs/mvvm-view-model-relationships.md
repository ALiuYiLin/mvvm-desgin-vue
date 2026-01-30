# 视图与模型之间的关系 (MVVM)

在 MVVM 架构中，视图 (View) 与模型/视图模型 (Model/ViewModel) 之间通过数据绑定和事件系统建立联系。以下是主要的关系类型总结：

## 1. 基础关系

1.  **显隐控制 (Show/Hide)**
    *   **关系**：`State (Boolean) => View (Visibility)`
    *   **描述**：根据状态控制视图的显示与隐藏。
    *   **示例**：`show(state) => view`，如 Vue 中的 `v-show`。

2.  **文本值绑定 (Text Interpolation)**
    *   **关系**：`State (String/Number) => View (Text Content)`
    *   **描述**：视图的文本内容绑定到对象的某个属性。
    *   **示例**：`view.text = object.xxx`，如 Vue 中的 `{{ value }}`。

3.  **事件绑定 (Event Binding)**
    *   **关系**：`View (Event) => ViewModel (Method)`
    *   **描述**：视图触发事件（点击、输入等），调用模型中的方法进行处理。
    *   **示例**：`@click="handler"`。

## 2. 补充关系类型

4.  **双向数据绑定 (Two-way Data Binding)**
    *   **关系**：`View (Input) ⇄ Model`
    *   **描述**：视图状态的变化（如表单输入）自动更新模型，模型变化也更新视图。
    *   **场景**：输入框 (`input`, `textarea`)、复选框、下拉菜单。如 Vue 中的 `v-model`。

5.  **列表/循环渲染 (List/Collection Rendering)**
    *   **关系**：`Model (Array/List) => View (List Items)`
    *   **描述**：模型中的一个数组或集合映射为视图中的一组重复 DOM 元素。当数组增删改时，视图列表自动更新。
    *   **场景**：商品列表、评论区、表格数据。如 Vue 中的 `v-for`。

6.  **属性绑定 (Attribute Binding)**
    *   **关系**：`Model (Value) => View (Attribute)`
    *   **描述**：绑定 HTML 元素的标准属性（非文本内容）。
    *   **场景**：图片的 `src`、链接的 `href`、按钮的 `disabled` 状态、元素的 `id` 或自定义属性。如 Vue 中的 `v-bind` 或 `:`。

7.  **样式与类名绑定 (Class & Style Binding)**
    *   **关系**：`Model (State) => View (CSS Class/Style)`
    *   **描述**：根据数据的状态动态切换 CSS 类名或内联样式，从而改变视图的外观。
    *   **场景**：选中高亮 (`.active`)、错误状态变红 (`.error`)、动态计算宽度。

8.  **结构性渲染 (Structural Rendering)**
    *   **关系**：`Model (Boolean) => View (Existence)`
    *   **描述**：决定元素是否在 DOM 树中存在，不仅仅是 CSS 的显示隐藏。
    *   **场景**：权限控制（无权限则不渲染节点）、Tab 页切换。如 Vue 中的 `v-if`。

9.  **引用/直接访问 (Ref/Element Access)**
    *   **关系**：`ViewModel => View (DOM Instance)`
    *   **描述**：逻辑层需要直接操作 DOM 元素（如获取焦点、测量尺寸、Canvas 绘图）。
    *   **场景**：打开弹窗后自动聚焦输入框、滚动到底部。如 Vue 中的 `ref`。

10. **内容分发/插槽 (Content Projection/Slots)**
    *   **关系**：`Parent View => Child View`
    *   **描述**：父组件决定子组件内部某一部分显示什么内容。
    *   **场景**：通用弹窗组件的“内容区域”、布局组件。
