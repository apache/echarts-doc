
{{ target: partial-tooltip-introduction }}

**提示框组件的通用介绍：**

提示框组件可以设置在多种地方：

+ 可以设置在全局，即 [tooltip](~tooltip)

+ 可以设置在坐标系中，即 [grid.tooltip](~grid.tooltip)、[polar.tooltip](~polar.tooltip)、[single.tooltip](~single.tooltip)

+ 可以设置在系列中，即 [series.tooltip](~series.tooltip)

+ 可以设置在系列的每个数据项中，即 [series.data.tooltip](~series.data.tooltip)



{{ target: partial-tooltip-in-coords }}

## tooltip(Object)

{{ if: ${version} }}
{{ use: partial-version(
    version = '5.1.0'
) }}
{{ /if }}

本坐标系特定的 tooltip 设定。

{{ use: partial-tooltip-introduction() }}

{{ use: partial-tooltip-coords-common(
    prefix = '##',
    noAxis = ${noAxis}
) }}

{{ use: partial-tooltip-common(
    scope = 'coordSys',
    prefix = '##'
) }}



{{ target: partial-tooltip-in-coords-item }}

### tooltip(Object)

{{ if: ${version} }}
{{ use: partial-version(
    version = '5.1.0'
) }}
{{ /if }}

本 ${componentItemDesc} 中特定的 tooltip 设定。

{{ use: partial-tooltip-coords-common(
    prefix = '###',
    noAxis = ${noAxis}
) }}

{{ use: partial-tooltip-common(
    scope = 'coordSysItem',
    prefix = '###'
) }}



{{ target: partial-tooltip-in-series }}

## tooltip(Object)

本系列特定的 tooltip 设定。

{{ use: partial-tooltip-common(
    scope = 'series',
    prefix = '##'
) }}



{{ target: partial-tooltip-in-series-data }}

### tooltip(Object)

本系列每个数据项中特定的 tooltip 设定。

{{ use: partial-tooltip-common(
    scope = 'seriesData',
    prefix = '###'
) }}



{{ target: partial-tooltip-scope-tip }}

{{ if: ${scope} === 'series' }}
<br>
> **注意：**`series.tooltip` 仅在 [tooltip.trigger](~tooltip.trigger) 为 `'item'` 时有效。<br>

{{ elif: ${scope} === 'seriesData' }}
> **注意：**`series.data.tooltip` 仅在 [tooltip.trigger](~tooltip.trigger) 为 `'item'` 时有效。<br>
{{ /if }}



{{ target: partial-tooltip-coords-common }}

#${prefix} show(boolean) = true

<ExampleUIControlBoolean default="true" />

是否显示提示框组件。

{{ if: !${noAxis} }}
包括提示框浮层和 [axisPointer](~tooltip.axisPointer)。
{{ /if }}

{{ if: !${noAxis} }}
#${prefix} trigger(string) = 'item'

<ExampleUIControlEnum options="item,axis,none" default="item" />

触发类型。

可选：
+ `'item'`

    数据项图形触发，主要在散点图，饼图等无类目轴的图表中使用。

+ `'axis'`

    坐标轴触发，主要在柱状图，折线图等会使用类目轴的图表中使用。

    在 ECharts 2.x 中只支持类目轴上使用 axis trigger，在 ECharts 3 中支持在[直角坐标系](~grid)和[极坐标系](~polar)上的所有类型的轴。并且可以通过 [axisPointer.axis](~tooltip.axisPointer.axis) 指定坐标轴。

+ `'none'`

    什么都不触发。

#${prefix} axisPointer(Object)

坐标轴指示器配置项。

`tooltip.axisPointer` 是配置坐标轴指示器的快捷方式。实际上坐标轴指示器的全部功能，都可以通过轴上的 axisPointer 配置项完成（例如 [xAxis.axisPointer](~xAxis.axisPointer) 或 [angleAxis.axisPointer](~angleAxis.axisPointer)）。但是使用 `tooltip.axisPointer` 在简单场景下会更方便一些。

> **注意：** `tooltip.axisPointer` 中诸配置项的优先级低于轴上的 axisPointer 的配置项。

{{ use: partial-axisPointer-introduction() }}

##${prefix} type(string) = 'line'

<ExampleUIControlEnum options="none,line,shadow,cross" default="line" />

指示器类型。

可选
+ `'line'` 直线指示器

+ `'shadow'` 阴影指示器

+ `'none'` 无指示器

+ `'cross'` 十字准星指示器。其实是种简写，表示启用两个正交的轴的 axisPointer。

##${prefix} axis(string) = 'auto'

指示器的坐标轴。

默认情况，坐标系会自动选择显示哪个轴的 axisPointer（默认取类目轴或者时间轴）。

可以是 `'x'`, `'y'`, `'radius'`, `'angle'`。

{{ use: partial-axisPointer-tooltip-shared(
    prefix = "#" + ${prefix}
) }}

##${prefix} crossStyle(Object)

[axisPointer.type](~tooltip.axisPointer.type) 为 `'cross'` 时有效。

{{ use: partial-line-style(
    prefix = "##" + ${prefix},
    defaultColor = "#555",
    defaultWidth = 1,
    defaultType = "dashed"
) }}

{{ use: partial-animation(
    prefix = '#' + ${prefix},
    defaultAnimationEasingUpdate = 'exponentialOut',
    defaultAnimationDurationUpdate = 200
) }}
{{ /if }}



{{ target: partial-tooltip-common }}

{{ if: ${scope} === 'series' || ${scope} === 'seriesData' }}
#${prefix} show(boolean) = true

是否显示提示框。

{{ /if }}
{{ if: ${scope} === 'series' }}
#${prefix} trigger(string|boolean) = 'item'

覆盖本系列的提示框触发类型。

可选值：
+ `'item'`
+ `'axis'`
+ `'none'` 或 `false`：不触发本系列提示框。

{{ /if }}
#${prefix} position(string|Array|Function)

{{ use: partial-tooltip-scope-tip(
    scope = ${scope}
) }}

提示框浮层的位置，默认不设置时位置会跟随鼠标的位置。

可选：

+ `Array`

    通过数组表示提示框浮层的位置，支持数字设置绝对位置，百分比设置相对位置。

    示例:

    ```ts
    // 绝对位置，相对于容器左侧 10px, 上侧 10 px
    position: [10, 10]
    // 相对位置，放置在容器正中间
    position: ['50%', '50%']
    ```

+ `Function`

    回调函数，格式如下：
    ```ts
    (point: Array, params: Object|Array.<Object>, dom: HTMLDomElement, rect: Object, size: Object) => Array
    ```

    **参数：**<br>
    point: 鼠标位置，如 [20, 40]。<br>
    params: 同 formatter 的参数相同。<br>
    dom: tooltip 的 dom 对象。<br>
    rect: 只有鼠标在图形上时有效，是一个用`x`, `y`, `width`, `height`四个属性表达的图形包围盒。<br>
    size: 包括 dom 的尺寸和 echarts 容器的当前尺寸，例如：`{contentSize: [width, height], viewSize: [width, height]}`。<br>

    **返回值：**<br>
    可以是一个表示 tooltip 位置的数组，数组值可以是绝对的像素值，也可以是相  百分比。<br>
    也可以是一个对象，如：`{left: 10, top: 30}`，或者 `{right: '20%', bottom: 40}`。<br>

    如下示例：
    ```ts
    position: function (point, params, dom, rect, size) {
        // 固定在顶部
        return [point[0], '10%'];
    }
    ```
    或者：
    ```ts
    position: function (pos, params, dom, rect, size) {
        // 鼠标在左侧时 tooltip 显示到右侧，鼠标在右侧时 tooltip 显示到左侧。
        var obj = {top: 60};
        obj[['left', 'right'][+(pos[0] < size.viewSize[0] / 2)]] = 5;
        return obj;
    }
    ```


+ `'inside'`

    鼠标所在图形的内部中心位置，只在 [trigger](~tooltip.trigger) 为`'item'`的时候有效。

+ `'top'`

    鼠标所在图形上侧，只在 [trigger](~tooltip.trigger) 为`'item'`的时候有效。

+ `'left'`

    鼠标所在图形左侧，只在 [trigger](~tooltip.trigger) 为`'item'`的时候有效。

+ `'right'`

    鼠标所在图形右侧，只在 [trigger](~tooltip.trigger) 为`'item'`的时候有效。

+ `'bottom'`

    鼠标所在图形底侧，只在 [trigger](~tooltip.trigger) 为`'item'`的时候有效。

#${prefix} formatter(string|Function)

{{ use: partial-tooltip-scope-tip(
    scope = ${scope}
) }}

提示框浮层内容格式器，支持字符串模板和回调函数两种形式。

**1. 字符串模板**

模板变量有 `{a}`, `{b}`，`{c}`，`{d}`，`{e}`，分别表示系列名，数据名，数据值等。
在 [trigger](~tooltip.trigger) 为 `'axis'` 的时候，会有多个系列的数据，此时可以通过 `{a0}`, `{a1}`, `{a2}` 这种后面加索引的方式表示系列的索引。
不同图表类型下的 `{a}`，`{b}`，`{c}`，`{d}` 含义不一样。
其中变量`{a}`, `{b}`, `{c}`, `{d}`在不同图表类型下代表数据含义为：

+ 折线（区域）图、柱状（条形）图、K线图 : `{a}`（系列名称），`{b}`（类目值），`{c}`（数值）, `{d}`（无）

+ 散点图（气泡）图 : `{a}`（系列名称），`{b}`（数据名称），`{c}`（数值数组）, `{d}`（无）

+ 地图 : `{a}`（系列名称），`{b}`（区域名称），`{c}`（合并数值）, `{d}`（无）

+ 饼图、仪表盘、漏斗图: `{a}`（系列名称），`{b}`（数据项名称），`{c}`（数值）, `{d}`（百分比）

更多其它图表模板变量的含义可以见相应的图表的 label.formatter 配置项。

**示例：**
```ts
formatter: '{b0}: {c0}<br />{b1}: {c1}'
```

`{c0}` 中的数字是系列索引。字符串模板不支持用 `{c.count}` 这样的写法读取字段。例如，当 [dataset.source](~dataset.source) 中的每行数据都是带有 `count` 字段的对象时，可以通过回调函数读取该字段：

```js
tooltip: {
    trigger: 'item',
    formatter: params => echarts.format.encodeHTML(params.data.count)
}
```


**2. 回调函数**

回调函数格式：

```ts
(params: Object|Array, ticket: string, callback: (ticket: string, html: string | HTMLElement | HTMLElement[])) => string | HTMLElement | HTMLElement[]
```

支持返回 HTML 字符串或者创建的 DOM 实例。

{{ use: partial-security-warning(
    desc: 'tooltip 是用 HTML 实现的（除非 [tooltip.renderMode](~tooltip.renderMode) 设为 `richText`）。允许用此方式定制 HTML。传入 HTML 前须要对其内容进行正确转义。'
)}}

组装 HTML 字符串时，**必须进行 HTML 转义（HTML-escaping）**。例如：
```js
{
    tooltip: {
        formatter: params => {
            const { name, value } = params;
            // 必须进行 HTML 转义。
            // 否则，如果 name 或 value 中含有功能性字符，如 '<' '>' 等，
            // 则可能渲染不正确。
            // 同时，如果 name 或 value 的值来自于“非受信任”的来源，则可能被注入恶意代码；
            // 如果未被转义，则会被运行。
            return echarts.format.encodeHTML(name)
                + '<b>' + echarts.format.encodeHTML(value) + '</b>';
            // 注：`echarts.format.encodeHTML` 是个工具函数，把特殊字符
            //  （'&'、'<'、'>'、'"'、"'"）转换成他们对应的 HTML entities.
            //  这只是个例子，任何 HTML 转义工具函数都可使用。
        }
    }
}
```

第一个参数 `params` 是 formatter 需要的数据集。格式如下：

{{ use: partial-formatter-params-structure(
    extra = {
        percent: {
            desc: '饼图/漏斗图的百分比',
            type: 'number'
        },
        treePathInfo: {
            desc: '旭日图中当前节点的祖先节点（包括自身）',
            type: 'Array'
        },
        treeAncestors: {
            desc: '树图/矩形树图中当前节点的祖先节点（包括自身）',
            type: 'Array'
        },
        isTruncated: {
            desc: '坐标轴标签文本是否溢出隐藏，可以使用此函数判断是否需要弹出提示框',
            type: 'Function'
        },
        tickIndex: {
            desc: '当前坐标轴标签刻度索引',
            type: 'number'
        }
    }
) }}

在 [trigger](~tooltip.trigger) 为 `'axis'` 的时候，或者 tooltip 被 [axisPointer](~xAxis.axisPointer) 触发的时候，`params` 是多个系列的数据数组。其中每项内容格式同上，并且，

{{ use: partial-formatter-params-structure() }}

第二个参数 `ticket` 是异步回调标识，配合第三个参数 `callback` 使用。
第三个参数 `callback` 是异步回调，在提示框浮层内容是异步获取的时候，可以通过 callback 传入上述的 `ticket` 和 `html` 更新提示框浮层内容。

示例：
```ts
formatter: function (params, ticket, callback) {
    $.get('detail?name=' + params.name, function (content) {
        callback(ticket, toHTML(content));
    });
    return 'Loading';
}
```

{{ if: !${noValueFormatter} }}
#${prefix} valueFormatter(string)

{{ use: partial-version(
    version = '5.3.0'
) }}

tooltip 中数值显示部分的格式化回调函数。

回调函数格式：

```ts
(value: number | string, dataIndex: number) => string
```

{{ use: partial-version(
    feature = '`dataIndex` 参数。但是其值当 `dataZoom` 存在时不合理，因为所取的值是数据被 `dataZoom` 过滤后的 index。',
    version = '5.5.0'
) }}
{{ use: partial-version(
    feature = '`dataIndex` 参数修正 `dataZoom` 过滤前的 index',
    version = '6.1.0'
) }}

示例：

```ts
// 添加 $ 前缀
valueFormatter: (value) => '$' + value.toFixed(2)
```
> **[注]:** 不同于 [tooltip.formater](~tooltip.formatter)，本方式不支持返回原始 HTML。返回内容渲染前会被自动按需转义。
{{ /if }}

#${prefix} backgroundColor(Color) = 'rgba(50,50,50,0.7)'

{{ use: partial-tooltip-scope-tip(
    scope = ${scope}
) }}

提示框浮层的背景颜色。

#${prefix} borderColor(Color) = '#333'

<ExampleUIControlColor default="#333" />

{{ use: partial-tooltip-scope-tip(
    scope = ${scope}
) }}

提示框浮层的边框颜色。

#${prefix} borderWidth(number) = 0

<ExampleUIControlNumber default="0" step="0.5" />

{{ use: partial-tooltip-scope-tip(
    scope = ${scope}
) }}

提示框浮层的边框宽。

#${prefix} padding(number) = 5

<ExampleUIControlVector dims="T,R,B,L" default="5,5,5,5" />

{{ use: partial-tooltip-scope-tip(
    scope = ${scope}
) }}

{{ use: partial-padding(
    componentName = '提示框浮层'
) }}

#${prefix} textStyle(Object)

{{ use: partial-tooltip-scope-tip(
    scope = ${scope}
) }}

提示框浮层的文本样式。

{{ use: partial-simple-text-style(
    prefix = "#" + ${prefix},
    defaultColor = "'#fff'",
    defaultFontSize = 14
) }}

#${prefix} extraCssText(string)

<ExampleUIControlText />

{{ use: partial-tooltip-scope-tip(
    scope = ${scope}
) }}

额外附加到浮层的 css 样式。如下为浮层添加阴影的示例：

```ts
extraCssText: 'box-shadow: 0 0 3px rgba(0, 0, 0, 0.3);'
```

{{ use: partial-security-warning(
    desc: 'tooltip 是用 HTML 实现的（除非 [tooltip.renderMode](~tooltip.renderMode) 设为 `richText`）。允许用此方式定制 toolbox 外壳的 CSS text。',
    securityRiskExclamation: '如果此 CSS text 来自于“不受信任”的来源，必须考虑 **安全风险**。'
)}}
