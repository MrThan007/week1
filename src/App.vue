<template>
  <div class="layout">
    <!-- Sidebar -->
    <aside class="sidebar">
      <h2>📊 Dashboard</h2>
      <ul>
        <li><a href="#">Summary</a></li>
        <li><a href="#">Statistics</a></li>
        <li><a href="#">Reports</a></li>
        <li><a href="#">Settings</a></li>
      </ul>
    </aside>

    <!-- Main -->
    <div class="main">
      <header class="header">
        <h1>Dashboard</h1>
      </header>

      <div class="container">
        <!-- Summary Cards -->
        <section class="summary">
          <div class="sum-card">
            <h3>👥 Total Users</h3>
            <div class="value">{{ summary.users }}</div>
          </div>
          <div class="sum-card">
            <h3>💵 Total Revenue</h3>
            <div class="value">\${{ summary.revenue }}</div>
          </div>
          <div class="sum-card">
            <h3>📦 Total Orders</h3>
            <div class="value">{{ summary.orders }}</div>
          </div>
          <div class="sum-card">
            <h3>📈 Growth</h3>
            <div class="value">{{ summary.growth }}%</div>
          </div>
        </section>

        <!-- Charts -->
        <section class="grid">
          <div class="card">
            <h2>📈 Real-time Line Chart</h2>
            <canvas ref="lineRef"></canvas>
          </div>
          <div class="card">
            <h2>📊 Sales (Bar Chart)</h2>
            <canvas ref="barRef"></canvas>
          </div>
          <div class="card">
            <h2>🥧 Browser Usage Pie Chart</h2>
            <canvas ref="pieRef"></canvas>
          </div>
          <div class="card">
            <h2>📊 Mixed Chart</h2>
            <canvas ref="mixedRef"></canvas>
          </div>
        </section>

        <!-- Table with Filter -->
        <section class="card">
          <h2>📋 Orders Table</h2>
          <div class="btn-group">
            <button @click="filterTable('all')">All</button>
            <button @click="filterTable('pending')">Pending</button>
            <button @click="filterTable('completed')">Completed</button>
          </div>
          <table>
            <thead>
              <tr>
                <th>ID</th>
                <th>Customer</th>
                <th>Total</th>
                <th>Status</th>
                <th>Actions</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="order in filteredOrders" :key="order.id">
                <td>{{ order.id }}</td>
                <td><input v-model="order.name" /></td>
                <td><input type="number" v-model.number="order.total" /></td>
                <td>
                  <select v-model="order.status">
                    <option value="pending">Pending</option>
                    <option value="completed">Completed</option>
                  </select>
                </td>
                <td>
                  <button @click="deleteOrder(order.id)">Delete</button>
                </td>
              </tr>
            </tbody>
          </table>
        </section>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, onMounted, onBeforeUnmount, watch } from 'vue'
import Chart from 'chart.js/auto'

// Letters (Users)
const letters = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ'

// Orders data
const orders = reactive([])
for (let i = 0; i < letters.length; i++) {
  orders.push({
    id: i + 1,
    name: `User ${letters[i]}`,
    total: Math.floor(Math.random() * 500) + 50,
    status: Math.random() > 0.5 ? 'pending' : 'completed'
  })
}

// Summary
const summary = reactive({
  users: computed(() => orders.length),
  revenue: computed(() => orders.reduce((sum, o) => sum + o.total, 0)),
  orders: computed(() => orders.length),
  growth: Math.floor(Math.random() * 20)
})

// Filter orders
const filteredOrders = ref([...orders])
function filterTable(status){
  if(status === 'all') filteredOrders.value = [...orders]
  else filteredOrders.value = orders.filter(o => o.status === status)
}

// Delete order
function deleteOrder(id){
  const index = orders.findIndex(o => o.id === id)
  if(index !== -1) orders.splice(index, 1)
  filterTable('all')
}

// Chart refs
const lineRef = ref(null)
const barRef = ref(null)
const pieRef = ref(null)
const mixedRef = ref(null)

// Chart instances
let lineChart, barChart, pieChart, mixedChart
let t = 0
let timerId

function renderCharts(){
  if(lineChart) lineChart.destroy()
  if(barChart) barChart.destroy()
  if(pieChart) pieChart.destroy()
  if(mixedChart) mixedChart.destroy()

  // Line chart
  lineChart = new Chart(lineRef.value, {
    type:'line',
    data:{labels: orders.map(o=>o.name), datasets:[{label:'Revenue', data: orders.map(o=>o.total), borderColor:'#4CAF50', fill:true}]},
    options:{responsive:true}
  })
  
  // Bar chart
  barChart = new Chart(barRef.value,{
    type:'bar',
    data:{labels: orders.map(o=>o.name), datasets:[{label:'Revenue', data: orders.map(o=>o.total), backgroundColor:'orange'}]},
    options:{responsive:true}
  })

  // Pie chart
  pieChart = new Chart(pieRef.value,{
    type:'pie',
    data:{labels:['Pending','Completed'], datasets:[{data:[orders.filter(o=>o.status==='pending').length, orders.filter(o=>o.status==='completed').length], backgroundColor:['red','green']}]},
    options:{responsive:true}
  })

  // Mixed chart
  mixedChart = new Chart(mixedRef.value,{
    data:{labels: orders.map(o=>o.name), datasets:[
      {type:'bar', label:'Bar', data: orders.map(o=>o.total), backgroundColor:'purple'},
      {type:'line', label:'Line', data: orders.map(o=>o.total), borderColor:'orange'}
    ]},
    options:{responsive:true, scales:{y:{beginAtZero:true}}}
  })
}

// Watch orders changes
watch(orders, () => renderCharts(), {deep:true})

onMounted(() => renderCharts())
onBeforeUnmount(() => [lineChart, barChart, pieChart, mixedChart].forEach(c=>c?.destroy?.()))
</script>

<style scoped>
/* Layout */
.layout { display:flex; min-height:100vh; font-family:Arial, sans-serif; }
.sidebar { width:220px; background:#1f2937; color:#fff; padding:20px; }
.sidebar h2 { text-align:center; margin-bottom:20px; }
.sidebar ul { list-style:none; padding:0; }
.sidebar li { margin-bottom:10px; }
.sidebar a { display:block; padding:10px 15px; color:#fff; text-decoration:none; border-radius:6px; transition:all 0.3s ease; }
.sidebar a:hover { background:#374151; padding-left:20px; }
.main { flex:1; background:#f3f4f6; padding:20px; }
.header { margin-bottom:20px; background:#4e46e5ce; border-radius:12px; padding:10px; color:white; text-align:center; }

/* Summary cards */
.summary { display:flex; gap:15px; margin-bottom:20px; }
.sum-card { flex:1; background:#1a338785; padding:15px; border-radius:8px; box-shadow:0 2px 5px rgba(0,0,0,0.1); text-align:center; }
.sum-card .value { font-size:24px; font-weight:bold; margin-top:10px; }

/* Grid Charts */
.grid { display:grid; grid-template-columns:repeat(auto-fit, minmax(250px,1fr)); gap:15px; margin-bottom:20px; }
.card { background:#1a338785; padding:15px; border-radius:8px; box-shadow:0 2px 5px rgba(0,0,0,0.1); }

/* Orders table */
.card table { width:100%; border-collapse:collapse; }
.card table th, .card table td { padding:8px; border-bottom:1px solid #ddd; text-align:left; }
.card input, .card select { width:90%; padding:3px; border-radius:4px; border:1px solid #ccc; }
.card button { padding:5px 8px; border:none; border-radius:5px; background:#e74c3c; color:white; cursor:pointer; }
.card button:hover { background:#c0392b; }
.btn-group { margin-bottom:10px; }
.btn-group button { padding:5px 12px; margin-right:5px; border:none; border-radius:5px; cursor:pointer; background:#4f46e5; color:white; }
.btn-group button:hover { background:#6366f1; }
</style>
