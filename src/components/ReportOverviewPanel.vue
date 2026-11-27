<template>
  <div class="report-panel panel">
    <!-- 模块自身 loading：明细接口请求期间遮罩面板 -->
    <div v-if="loading" class="report-loading">
      <span class="loading-ring"></span>
      <span class="loading-text">数据加载中…</span>
    </div>
    <div class="panel-title">
      <span class="panel-title-text">国家报表</span>
    </div>

    <!-- 验收反馈：统计卡 + 柱状图共占 50%，下面明细列表占 50% -->
    <div class="report-top">
    <div class="kpi-grid">
      <div class="kpi-card">
        <div class="kpi-label">报表总数</div>
        <div class="kpi-value">{{ currentReport.reportTotal }}</div>
      </div>
      <div class="kpi-card">
        <div class="kpi-label">任务总数</div>
        <div class="kpi-value">{{ currentReport.taskTotal }}</div>
      </div>
      <div class="kpi-card">
        <div class="kpi-label">数据总量</div>
        <div class="kpi-value">{{ currentReport.quantityTotal }}</div>
      </div>
      <div
        v-for="card in statusCards"
        :key="card.key"
        class="kpi-card"
      >
        <div class="kpi-label">{{ card.label }}</div>
        <div class="kpi-value" :class="card.accent">{{ card.value }}</div>
      </div>
    </div>

    <div class="dist-title">分布情况</div>
    <div class="dist-chart-wrap">
      <div ref="distributionRef" class="chart-dist"></div>
    </div>
    </div>

    <div class="report-bottom">
    <div class="dashboard-tabs detail-tabs">
      <span
        v-for="tab in detailTabs"
        :key="tab.key"
        class="dashboard-tab"
        :class="{ active: detailTab === tab.key }"
        @click="switchTab(tab.key)"
      >{{ tab.label }}</span>
    </div>

    <div ref="tableHost" class="detail-table-wrap">
    <!-- 不加 loading 遮罩：接口排队/失败时列表仍展示演示数据并持续自动滚动 -->
    <!-- 报表情况 / 任务情况列不同，按页签动态渲染（原型：任务情况 7 列） -->
    <el-table
      v-if="detailTab === 'report'"
      :data="list"
      size="small"
      class="detail-table"
      height="100%"
    >
      <el-table-column prop="name" label="报表名称" min-width="150">
        <template #default="{ row }">
          <el-tooltip :content="row.name" effect="dark" placement="top" :show-after="100" popper-class="cell-full-tip">
            <span class="cell-ellipsis">{{ row.name }}</span>
          </el-tooltip>
        </template>
      </el-table-column>
      <el-table-column prop="dept" label="派发部委" width="110">
        <template #default="{ row }">
          <el-tooltip :content="row.dept" effect="dark" placement="top" :show-after="100" popper-class="cell-full-tip">
            <span class="cell-ellipsis">{{ row.dept }}</span>
          </el-tooltip>
        </template>
      </el-table-column>
      <el-table-column prop="freq" label="频次" width="60" align="center" />
      <el-table-column prop="time" label="下发时间" width="116" align="center" />
      <el-table-column prop="status" label="状态" width="74" align="center">
        <template #default="{ row }">
          <span class="status-tag" :class="statusClass(row.status)">{{ row.status }}</span>
        </template>
      </el-table-column>
    </el-table>
    <el-table
      v-else
      :data="list"
      size="small"
      class="detail-table"
      height="100%"
    >
      <el-table-column prop="name" label="任务名称" min-width="150">
        <template #default="{ row }">
          <el-tooltip :content="row.name" effect="dark" placement="top" :show-after="100" popper-class="cell-full-tip">
            <span class="cell-ellipsis">{{ row.name }}</span>
          </el-tooltip>
        </template>
      </el-table-column>
      <el-table-column prop="dept" label="下发部门" width="110">
        <template #default="{ row }">
          <el-tooltip :content="row.dept" effect="dark" placement="top" :show-after="100" popper-class="cell-full-tip">
            <span class="cell-ellipsis">{{ row.dept }}</span>
          </el-tooltip>
        </template>
      </el-table-column>
      <el-table-column prop="progress" label="填报进度" width="80" align="center" />
      <el-table-column prop="dataVolume" label="数据量" width="70" align="center" />
      <el-table-column prop="deadline" label="填报截止时间" width="110" align="center" />
    </el-table>
    </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { chartFont } from '../config/typography'
import { ref, computed, onMounted, onBeforeUnmount, watch, nextTick } from 'vue'
import * as echarts from 'echarts'
import { useScaledData } from '../composables/useRegionData'
import { useRegionData } from '../composables/useRegionData'
import { useTableAutoScroll } from '../composables/useTableAutoScroll'
import { reportDetailList } from '../mock/data'

const { reportData, fetchDetailList } = useScaledData()
const { scaleVersion } = useRegionData()

const currentReport = computed(() => reportData.value.national)

const statusCards = computed(() => {
  const cards = (currentReport.value as any).statusCards
  return Array.isArray(cards) ? cards : []
})

/* ---------------- 明细表格（报表情况 / 任务情况） ---------------- */
const detailTabs = [
  { key: 'report', label: '报表情况' },
  { key: 'task', label: '任务情况' }
] as const
const detailTab = ref<'report' | 'task'>('report')

const currentPage = ref(1)
/** 明细列表一次取全量并自动滚动，不再分页（原型批注：直接获取所有，然后滚动） */
const pageSize = ref(500)
/** 首屏先用演示数据填充，接口就绪后由 loadDetail 覆盖，避免列表空白 */
const list = ref<any[]>([...reportDetailList] as any[])
const pageTotal = ref(reportDetailList.length)
const loading = ref(false)

const loadDetail = async () => {
  loading.value = true
  try {
    const res = await fetchDetailList({
      tab: 'national',
      type: detailTab.value,
      pageNum: currentPage.value,
      pageSize: pageSize.value
    })
    list.value = res.list
    pageTotal.value = res.total
  } catch {
    // 接口异常时保留当前/演示列表数据，避免白屏
  } finally {
    loading.value = false
  }
}

const switchTab = (key: 'report' | 'task') => {
  if (detailTab.value === key) return
  detailTab.value = key
  if (currentPage.value !== 1) currentPage.value = 1
  else loadDetail()
}

watch(currentPage, () => loadDetail())
watch(pageSize, () => {
  if (currentPage.value !== 1) currentPage.value = 1
  else loadDetail()
})

const statusClass = (status: string) => {
  if (status === '已建表') return 'status-green'
  if (status === '待签收') return 'status-orange'
  if (status === '待审核' || status === '待填报') return 'status-blue'
  if (status === '已签收') return 'status-teal'
  return 'status-blue'
}

/* ---------------- 分布情况图 ---------------- */
const dpr = window.devicePixelRatio || 1
const distributionRef = ref<HTMLElement | null>(null)
let chart: echarts.ECharts | null = null
let ro: ResizeObserver | null = null

const formatAxisCount = (value: number) => {
  const num = Number(value)
  if (Number.isNaN(num)) return String(value)
  return num.toLocaleString()
}

const updateChart = () => {
  if (!chart) return
  const distribution = currentReport.value.distribution
  if (!distribution.series.length) {
    chart.clear()
    return
  }
  const multiSeries = distribution.series.length > 1
  chart.setOption({
    tooltip: { trigger: 'axis', axisPointer: { type: 'shadow' } },
    legend: {
      show: multiSeries,
      data: distribution.series.map((item) => item.name),
      textStyle: { color: '#687ea9', fontSize: chartFont(12) },
      top: 0,
      right: 0,
      itemWidth: 12,
      itemHeight: 9
    },
    dataZoom: [{
      type: 'inside',
      yAxisIndex: 0,
      startValue: 0,
      endValue: 7,
      zoomOnMouseWheel: false,
      moveOnMouseWheel: true,
      moveOnMouseMove: true,
      filterMode: 'filter'
    }],
    grid: { top: multiSeries ? 18 : 4, right: 20, bottom: 6, left: 6, containLabel: true },
    xAxis: {
      type: 'value',
      axisLine: { lineStyle: { color: 'rgba(73,166,255,0.2)' } },
      axisLabel: { color: '#687ea9', fontSize: chartFont(11), formatter: (v: number) => formatAxisCount(v) },
      minInterval: 1,
      splitLine: { lineStyle: { color: 'rgba(73,166,255,0.08)' } }
    },
    yAxis: {
      type: 'category',
      inverse: true,
      data: distribution.categories,
      axisLine: { lineStyle: { color: 'rgba(73,166,255,0.2)' } },
      axisTick: { show: false },
      axisLabel: {
        color: '#687ea9',
        fontSize: chartFont(11),
        width: 76,
        overflow: 'truncate'
      },
      splitLine: { show: false }
    },
    series: distribution.series.map((series) => ({
      name: series.name,
      type: 'bar',
      data: series.data,
      itemStyle: {
        color: new echarts.graphic.LinearGradient(0, 0, 1, 0, [
          { offset: 0, color: series.color[0] },
          { offset: 1, color: series.color[1] }
        ]),
        borderRadius: [0, 4, 4, 0]
      },
      barMaxWidth: multiSeries ? 9 : 12,
      barCategoryGap: '14%',
      barGap: '20%',
      label: { show: !multiSeries, position: 'right', color: series.color[1], fontSize: chartFont(11), distance: 4 }
    }))
  }, true)
}

onMounted(() => {
  if (detailTab.value) loadDetail()
  nextTick(() => {
    if (distributionRef.value) {
      chart = echarts.init(distributionRef.value, undefined, { devicePixelRatio: dpr })
      updateChart()
      ro = new ResizeObserver(() => chart?.resize())
      ro.observe(distributionRef.value)
    }
  })
})

onBeforeUnmount(() => {
  ro?.disconnect()
  chart?.dispose()
  chart = null
})

watch(reportData, () => updateChart(), { deep: true })
watch(scaleVersion, () => chart?.resize())

/** 列表自动滚动：鼠标移入暂停、移出继续 */
const tableHost = ref<HTMLElement | null>(null)
// 页签切换会重建表格 DOM，把 tab 计入依赖以便重绑滚动容器
useTableAutoScroll(tableHost, () => `${detailTab.value}:${list.value.length}` as unknown as number)
</script>

<style scoped>
.report-panel {
  position: relative;
  height: 100%;
  display: flex;
  flex-direction: column;
  min-height: 0;
}

/* 模块 loading：深色半透明遮罩 + 青色旋转环 */
.report-loading {
  position: absolute;
  inset: 0;
  z-index: 8;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 10px;
  background: rgba(6, 16, 40, 0.55);
  backdrop-filter: blur(1px);
}

.loading-ring {
  width: 34px;
  height: 34px;
  border-radius: 50%;
  border: 3px solid rgba(26, 255, 239, 0.18);
  border-top-color: #1affef;
  animation: report-loading-spin 0.9s linear infinite;
}

@keyframes report-loading-spin {
  to { transform: rotate(360deg); }
}

.loading-text {
  color: #1affef;
  font-size: calc(13px * var(--font-boost-sm));
  letter-spacing: 2px;
}

/* 验收反馈：统计卡 + 柱状图共 50%，明细列表 50% */
.report-top {
  flex: 0 0 50%;
  min-height: 0;
  display: flex;
  flex-direction: column;
}

.report-bottom {
  flex: 1 1 0;
  min-height: 0;
  display: flex;
  flex-direction: column;
}

.detail-table-wrap {
  flex: 1 1 0;
  min-height: 0;
}

/* 数量统计紧凑，一行 3 个 */
.kpi-grid {
  flex: 0 0 auto;
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 6px;
  margin: 6px 0;
}

.kpi-card {
  background: var(--c-card-bg, rgba(30, 50, 100, 0.35));
  border: 1px solid var(--c-border, rgba(73, 166, 255, 0.25));
  border-radius: 4px;
  padding: 5px 4px;
  text-align: center;
}

.kpi-label {
  font-size: calc(11px * var(--font-boost-sm));
  color: var(--c-text, #bdd4ff);
}

.kpi-value {
  margin-top: 2px;
  font-size: calc(16px * var(--font-boost-md));
  font-weight: bold;
  color: var(--c-cyan, #1affef);
  font-family: 'DIN', 'Consolas', monospace;
}

.kpi-value.warning { color: #ffa150; }
.kpi-value.success { color: #35fcbd; }

.dist-title {
  flex: 0 0 auto;
  text-align: center;
  font-size: calc(13px * var(--font-boost-sm));
  color: #1affef;
  letter-spacing: 2px;
  margin-bottom: 2px;
}

.chart-dist {
  flex: 1 1 0;
  min-height: 0;
}

.dist-chart-wrap {
  flex: 1 1 0;
  min-height: 0;
  display: flex;
  flex-direction: column;
}

.detail-tabs {
  flex: 0 0 auto;
  justify-content: center;
  margin: 6px 0 4px;
}

.detail-table {
  height: 100%;
}

.table-foot {
  flex: 0 0 auto;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 4px 2px 0;
}

.page-total {
  font-size: calc(12px * var(--font-boost-sm));
  color: #687ea9;
}
</style>
