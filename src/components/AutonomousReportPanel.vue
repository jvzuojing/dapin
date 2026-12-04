<template>
  <div class="auto-report panel">
    <div class="panel-title">
      <span class="panel-title-text">数据表情况</span>
    </div>

    <div class="kpi-row">
      <div class="kpi-card">
        <div class="kpi-value">{{ view.ledgerCount }}<small>张</small></div>
        <div class="kpi-label">数据表总数</div>
      </div>
      <div class="kpi-card">
        <div class="kpi-value">{{ view.dataCount }}<small>{{ view.dataUnit }}</small></div>
        <div class="kpi-label">累计数据总量</div>
      </div>
      <div class="kpi-card">
        <div class="kpi-value">{{ view.issueCount }}</div>
        <div class="kpi-label">涉及下发部门总数</div>
      </div>
    </div>

    <div class="charts-row">
      <div class="chart-col chart-col-bar">
        <div class="sec-title">数据表分布情况</div>
        <div ref="barRef" class="chart-bar"></div>
      </div>
      <div class="chart-col chart-col-donut">
        <div class="sec-title">按周期统计</div>
        <div ref="donutRef" class="chart-donut"></div>
      </div>
    </div>

    <div ref="tableHost" class="table-wrap">
      <el-table :data="view.tableData" size="small" class="list-table" height="100%">
        <el-table-column type="index" label="序号" width="48" align="center" show-overflow-tooltip />
        <el-table-column prop="name" label="数据表名称" min-width="170">
          <template #default="{ row }">
            <el-tooltip :content="row.name" effect="dark" placement="top" :show-after="100" popper-class="cell-full-tip">
              <span class="cell-ellipsis">{{ row.name }}</span>
            </el-tooltip>
          </template>
        </el-table-column>
        <el-table-column prop="dept" label="发布部门名称" width="150">
          <template #default="{ row }">
            <el-tooltip :content="row.dept" effect="dark" placement="top" :show-after="100" popper-class="cell-full-tip">
              <span class="cell-ellipsis">{{ row.dept }}</span>
            </el-tooltip>
          </template>
        </el-table-column>
        <el-table-column prop="period" label="填报周期" width="80" align="center" />
        <el-table-column prop="volume" label="数据总量" width="80" align="center" />
        <el-table-column prop="time" label="下发时间" width="100" align="center" />
      </el-table>
    </div>
  </div>
</template>

<script setup lang="ts">
import { chartFont } from '../config/typography'
import { computed, onMounted, onBeforeUnmount, ref, watch } from 'vue'
import * as echarts from 'echarts'
import { useDashboardApi } from '../composables/useDashboardApi'
import { useTableAutoScroll } from '../composables/useTableAutoScroll'
import type { FillCountVO } from '../types/api'

/** 接口数据（getFillCount，isExtended=false）；未取到时降级为演示数据 */
const { autonomousFillCount } = useDashboardApi()

/** 演示数据：接口不可用 / 演示模式时保留原效果 */
const MOCK = {
  ledgerCount: '94',
  dataCount: '1000',
  dataUnit: '万',
  issueCount: '15',
  deptDist: [
    { name: '自治区住建厅', value: 40 },
    { name: '自治区林业和草原局', value: 33 },
    { name: '自治区总工会', value: 30 },
    { name: '自治区妇联', value: 25 },
    { name: '自治区农牧厅', value: 20 },
    { name: '自治区市场监督管理局', value: 15 },
    { name: '自治区农牧厅', value: 10 },
    { name: '自治区大数据中心', value: 5 }
  ],
  cycleDist: [
    { name: '每月', value: 200 },
    { name: '每年', value: 70 },
    { name: '每半年', value: 50 },
    { name: '每季度', value: 50 },
    { name: '每周', value: 20 },
    { name: '每天', value: 10 },
    { name: '动态更新', value: 2 }
  ],
  tableData: Array.from({ length: 20 }, () => ({
    name: '内蒙古自治区住房和城乡建设厅公共负责住房调整数据表',
    dept: '内蒙古自治区住房和城乡建设厅',
    period: '每月',
    volume: 75,
    time: '2026-08-11'
  }))
}

/** { 部门名: 张数 } → 柱状图数据（按数量降序） */
const toDist = (map: FillCountVO['deptLedgerCount'] | undefined) =>
  Object.entries(map ?? {})
    .map(([name, value]) => ({ name, value: Number(value) || 0 }))
    .sort((a, b) => b.value - a.value)

/** { 周期: 张数 } → 环形图数据（按数量降序） */
const toCycle = (map: FillCountVO['cycleLedgerCount'] | undefined) =>
  Object.entries(map ?? {})
    .map(([name, value]) => ({ name, value: Number(value) || 0 }))
    .sort((a, b) => b.value - a.value)

/** 累计数据量按原始条数返回，超过万级换算成「万」展示 */
const formatVolume = (value: number) =>
  value >= 10000
    ? { value: (value / 10000).toFixed(1), unit: '万' }
    : { value: String(value), unit: '条' }

const view = computed(() => {
  const raw = autonomousFillCount.value
  if (!raw) return MOCK

  const volume = formatVolume(Number(raw.ledgerDataCount ?? 0))
  return {
    ledgerCount: String(raw.ledgerCount ?? 0),
    dataCount: volume.value,
    dataUnit: volume.unit,
    issueCount: String(raw.ledgerIssueCount ?? 0),
    deptDist: toDist(raw.deptLedgerCount),
    cycleDist: toCycle(raw.cycleLedgerCount),
    tableData: (raw.ledgerListInfo ?? []).map((item) => ({
      name: item.ledgerName ?? '',
      dept: item.orgName ?? '',
      period: item.reportCycleName ?? '--',
      volume: Number(item.dataTotal ?? 0),
      time: item.lastOnlieTime ?? item.lastOnlineTime ?? '--'
    }))
  }
})

const dpr = window.devicePixelRatio || 1
const barRef = ref<HTMLElement | null>(null)
const donutRef = ref<HTMLElement | null>(null)
let chart: echarts.ECharts | null = null
let donutChart: echarts.ECharts | null = null
let ro: ResizeObserver | null = null

/** 轴标签统一限制字数，超出用省略号；悬停仍显示完整名称 */
const clipLabel = (text: string, max = 8) => (text.length > max ? `${text.slice(0, max)}…` : text)

/** 规范图表色 */
const CYCLE_COLORS = ['#49a6ff', '#1affef', '#35fcbd', '#ffd02b', '#ffa150', '#d569ff', '#ff4f4f']

/** 按周期统计环形图：外侧引导线标签（周期名 + 数量） */
const renderDonut = () => {
  if (!donutChart) return
  const dist = view.value.cycleDist
  donutChart.setOption(
    {
      tooltip: {
        trigger: 'item',
        formatter: (p: any) => `${p.name}：${p.value} 张（${p.percent}%）`
      },
      series: [
        {
          type: 'pie',
          radius: ['52%', '74%'],
          center: ['50%', '50%'],
          data: dist.map((d, i) => ({ ...d, itemStyle: { color: CYCLE_COLORS[i % CYCLE_COLORS.length] } })),
          itemStyle: { borderColor: 'rgba(6,16,40,0.9)', borderWidth: 2 },
          label: {
            color: '#bdd4ff',
            fontSize: chartFont(11),
            formatter: '{b}\n{c}',
            lineHeight: chartFont(14)
          },
          labelLine: {
            length: 10,
            length2: 12,
            lineStyle: { color: 'rgba(189,212,255,0.4)' }
          }
        }
      ]
    },
    true
  )
}

/** 单独抽出渲染函数：接口数据异步到达后重新 setOption */
const renderBar = () => {
  if (!chart) return
  const dist = view.value.deptDist
  chart.setOption(
    {
      tooltip: {
        trigger: 'axis',
        axisPointer: { type: 'shadow' },
        formatter: (params: any) => {
          const p = Array.isArray(params) ? params[0] : params
          if (!p) return ''
          return `${p.name}<br/>数据表数：${p.value} 张`
        }
      },
      grid: { top: 4, right: 30, bottom: 4, left: 14, containLabel: true },
      dataZoom: [
        {
          type: 'inside',
          yAxisIndex: 0,
          startValue: 0,
          endValue: 5,
          zoomOnMouseWheel: false,
          moveOnMouseWheel: true,
          filterMode: 'filter'
        }
      ],
      xAxis: {
        type: 'value',
        axisLabel: { color: '#687ea9', fontSize: chartFont(10), formatter: '{value}张' },
        splitLine: { lineStyle: { color: 'rgba(73,166,255,0.08)' } }
      },
      yAxis: {
        type: 'category',
        inverse: true,
        data: dist.map((d) => d.name),
        axisLine: { lineStyle: { color: 'rgba(73,166,255,0.2)' } },
        axisTick: { show: false },
        axisLabel: {
          color: '#bdd4ff', fontSize: chartFont(11, true), width: 108, margin: 10,
          overflow: 'truncate', rotate: 20,
          formatter: (v: string) => clipLabel(v)
        }
      },
      series: [
        {
          type: 'bar',
          data: dist.map((d) => d.value),
          itemStyle: {
            color: new echarts.graphic.LinearGradient(0, 0, 1, 0, [
              { offset: 0, color: '#49a6ff' },
              { offset: 1, color: '#1affef' }
            ]),
            borderRadius: [0, 3, 3, 0]
          },
          barMaxWidth: 10,
          label: { show: true, position: 'right', color: '#1affef', fontSize: chartFont(10), formatter: '{c}' }
        }
      ]
    },
    true
  )
}

onMounted(() => {
  if (barRef.value) {
    chart = echarts.init(barRef.value, undefined, { devicePixelRatio: dpr })
    renderBar()
  }
  if (donutRef.value) {
    donutChart = echarts.init(donutRef.value, undefined, { devicePixelRatio: dpr })
    renderDonut()
  }
  ro = new ResizeObserver(() => {
    chart?.resize()
    donutChart?.resize()
  })
  if (barRef.value) ro.observe(barRef.value)
  if (donutRef.value) ro.observe(donutRef.value)
})

watch(view, () => {
  renderBar()
  renderDonut()
})

onBeforeUnmount(() => {
  ro?.disconnect()
  chart?.dispose()
  chart = null
  donutChart?.dispose()
  donutChart = null
})

/** 明细表自动滚动：鼠标移入暂停、移出继续 */
const tableHost = ref<HTMLElement | null>(null)
useTableAutoScroll(tableHost, () => view.value.tableData.length)
</script>

<style scoped>
.auto-report {
  height: 100%;
  display: flex;
  flex-direction: column;
  min-height: 0;
}

.kpi-row {
  flex: 0 0 auto;
  display: grid;
  grid-template-columns: 1fr 1fr 1fr;
  gap: 8px;
  margin: 8px 0;
}

.kpi-card {
  text-align: center;
  background: rgba(30, 50, 100, 0.35);
  border: 1px solid rgba(73, 166, 255, 0.3);
  border-radius: 4px;
  padding: 8px 4px;
}

.kpi-value {
  font-size: calc(20px * var(--font-boost-lg));
  font-weight: bold;
  color: #1affef;
  font-family: 'DIN', 'Consolas', monospace;
}

.kpi-value small { font-size: calc(12px * var(--font-boost-sm)); margin-left: 2px; }

.kpi-label { margin-top: 2px; font-size: calc(12px * var(--font-boost-sm)); color: #bdd4ff; }

/* 分布情况 + 按周期统计 上下排布：柱状图占满整行不空旷，环形图有完整显示空间 */
.charts-row {
  flex: 1 1 0;
  min-height: 0;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.chart-col {
  display: flex;
  flex-direction: column;
  min-width: 0;
  min-height: 0;
}

.chart-col-bar { flex: 1.1 1 0; }
.chart-col-donut { flex: 1 1 0; }

.sec-title {
  flex: 0 0 auto;
  text-align: center;
  font-size: calc(13px * var(--font-boost-sm));
  color: #1affef;
  letter-spacing: 2px;
  margin: 2px 0;
}

.chart-bar { flex: 1 1 0; min-height: 0; }
.chart-donut { flex: 1 1 0; min-height: 0; }

/* 明细表占面板下部固定比例 */
.table-wrap {
  flex: 0 0 36%;
  min-height: 0;
}

.list-table { height: 100%; }
</style>
