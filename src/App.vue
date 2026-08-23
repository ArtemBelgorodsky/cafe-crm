<script setup>
import { computed, onMounted, reactive, ref } from 'vue'

const API_URL = 'https://a0fef933def598c1.mokky.dev'

const statuses = {
  new: 'Новый',
  cooking: 'В работе',
  ready: 'Готов',
  completed: 'Закрыт',
  canceled: 'Отменен',
}

const statusFlow = {
  new: 'cooking',
  cooking: 'ready',
  ready: 'completed',
}

const fallbackCategories = [
  { id: 1, name: 'Кофе', sortOrder: 10, color: '#6f4e37' },
  { id: 2, name: 'Завтраки', sortOrder: 20, color: '#c9823b' },
  { id: 3, name: 'Горячие блюда', sortOrder: 30, color: '#9f5f34' },
  { id: 4, name: 'Десерты', sortOrder: 40, color: '#b86b77' },
  { id: 5, name: 'Напитки', sortOrder: 50, color: '#5b8a72' },
]

const fallbackBranches = [
  { id: 1, name: 'Кафе на Центральной', address: 'ул. Центральная, 12', plan: 90000, isActive: true },
  { id: 2, name: 'Кафе у Парка', address: 'пр. Зеленый, 8', plan: 76000, isActive: true },
  { id: 3, name: 'Кафе на Вокзале', address: 'пл. Вокзальная, 2', plan: 68000, isActive: true },
]

const fallbackStaff = [
  { id: 1, name: 'Анна Соколова', role: 'cashier', branchId: 1, isActive: true },
  { id: 2, name: 'Илья Котов', role: 'cook', branchId: 1, isActive: true },
  { id: 3, name: 'Мария Лебедева', role: 'manager', branchId: 2, isActive: true },
]

const fallbackMenu = [
  { id: 1, name: 'Капучино', categoryId: 1, price: 190, cookNorm: 4, active: true },
  { id: 2, name: 'Раф ванильный', categoryId: 1, price: 260, cookNorm: 5, active: true },
  { id: 3, name: 'Омлет с сыром', categoryId: 2, price: 330, cookNorm: 9, active: true },
  { id: 4, name: 'Сэндвич с курицей', categoryId: 2, price: 360, cookNorm: 7, active: true },
  { id: 5, name: 'Паста с томатами', categoryId: 3, price: 520, cookNorm: 15, active: true },
  { id: 6, name: 'Крем-суп грибной', categoryId: 3, price: 410, cookNorm: 12, active: true },
  { id: 7, name: 'Чизкейк', categoryId: 4, price: 280, cookNorm: 3, active: true },
  { id: 8, name: 'Лимонад облепиха', categoryId: 5, price: 230, cookNorm: 4, active: true },
]

const fallbackOrders = [
  {
    id: 1201,
    branchId: 1,
    cashierId: 1,
    customerName: 'Гость 18',
    status: 'completed',
    discount: 5,
    channel: 'Зал',
    total: 627,
    createdAt: minutesAgo(96),
    updatedAt: minutesAgo(73),
  },
  {
    id: 1202,
    branchId: 2,
    cashierId: 3,
    customerName: 'Елена',
    status: 'ready',
    discount: 0,
    channel: 'Самовывоз',
    total: 980,
    createdAt: minutesAgo(21),
    updatedAt: minutesAgo(6),
  },
  {
    id: 1203,
    branchId: 1,
    cashierId: 1,
    customerName: 'Стол 4',
    status: 'cooking',
    discount: 10,
    channel: 'Зал',
    total: 531,
    createdAt: minutesAgo(14),
    updatedAt: minutesAgo(8),
  },
  {
    id: 1204,
    branchId: 3,
    cashierId: 1,
    customerName: 'Дмитрий',
    status: 'new',
    discount: 0,
    channel: 'Доставка',
    total: 820,
    createdAt: minutesAgo(3),
    updatedAt: minutesAgo(3),
  },
]

const fallbackOrderItems = [
  { id: 1, orderId: 1201, menuItemId: 1, quantity: 2, unitPrice: 190, cookNorm: 4 },
  { id: 2, orderId: 1201, menuItemId: 7, quantity: 1, unitPrice: 280, cookNorm: 3 },
  { id: 3, orderId: 1202, menuItemId: 5, quantity: 1, unitPrice: 520, cookNorm: 15 },
  { id: 4, orderId: 1202, menuItemId: 8, quantity: 2, unitPrice: 230, cookNorm: 4 },
  { id: 5, orderId: 1203, menuItemId: 3, quantity: 1, unitPrice: 330, cookNorm: 9 },
  { id: 6, orderId: 1203, menuItemId: 2, quantity: 1, unitPrice: 260, cookNorm: 5 },
  { id: 7, orderId: 1204, menuItemId: 6, quantity: 2, unitPrice: 410, cookNorm: 12 },
]

const fallbackShifts = [
  {
    id: 1,
    userId: 1,
    branchId: 1,
    openedAt: minutesAgo(180),
    closedAt: null,
    status: 'open',
    revenue: 627,
    ordersCount: 1,
  },
]

const categories = ref([...fallbackCategories])
const branches = ref([...fallbackBranches])
const staff = ref([...fallbackStaff])
const menu = ref([...fallbackMenu])
const rawOrders = ref([...fallbackOrders])
const orderItems = ref([...fallbackOrderItems])
const shifts = ref([...fallbackShifts])

const isLoading = ref(false)
const isSaving = ref(false)
const apiState = ref('Подключение к кассе')
const apiError = ref('')
const authError = ref('')
const authMode = ref('login')
const token = ref(localStorage.getItem('cafe_token') || '')
const currentUser = ref(null)
const activeSection = ref('dashboard')
const selectedCategory = ref('Все')
const orderSearch = ref('')
const selectedBranch = ref('all')

const newOrder = reactive({
  branchId: 1,
  cashierId: 1,
  customerName: '',
  channel: 'Зал',
  discount: 0,
  items: [],
})

const menuDraft = reactive({
  name: '',
  categoryId: 1,
  price: 250,
  cookNorm: 8,
})

const authForm = reactive({
  name: '',
  email: '',
  password: '',
  role: 'cashier',
  branchId: 1,
})

const sections = [
  { id: 'dashboard', label: 'Обзор' },
  { id: 'orders', label: 'Заказы' },
  { id: 'kds', label: 'Кухня' },
  { id: 'menu', label: 'Меню' },
  { id: 'branches', label: 'Команда' },
]

const orders = computed(() =>
  rawOrders.value.map((order) => ({
    ...order,
    items: orderItems.value
      .filter((item) => Number(item.orderId) === Number(order.id))
      .map((item) => ({
        menuItemId: Number(item.menuItemId),
        quantity: Number(item.quantity),
        unitPrice: Number(item.unitPrice),
        cookNorm: Number(item.cookNorm),
      })),
  })),
)

const isAdmin = computed(() => currentUser.value?.role === 'admin')
const visibleOrders = computed(() => {
  if (isAdmin.value) return orders.value
  return orders.value.filter((order) => Number(order.cashierId) === Number(currentUser.value?.id))
})
const currentCashier = computed(() => currentUser.value || staff.value.find((person) => person.role === 'cashier') || staff.value[0])
const activeShift = computed(() =>
  shifts.value.find(
    (shift) =>
      Number(shift.userId) === Number(currentUser.value?.id) &&
      shift.status === 'open' &&
      !shift.closedAt,
  ),
)
const currentUserShifts = computed(() =>
  shifts.value
    .filter((shift) => isAdmin.value || Number(shift.userId) === Number(currentUser.value?.id))
    .sort((a, b) => new Date(b.openedAt) - new Date(a.openedAt)),
)

const activeMenu = computed(() => menu.value.filter((item) => item.active))
const categoryNames = computed(() => ['Все', ...[...categories.value].sort(sortByOrder).map((item) => item.name)])
const filteredMenu = computed(() => {
  if (selectedCategory.value === 'Все') return activeMenu.value
  const category = categories.value.find((item) => item.name === selectedCategory.value)
  return activeMenu.value.filter((item) => Number(item.categoryId) === Number(category?.id))
})

const orderTotal = computed(() => calculateOrderTotal(newOrder))
const selectedOrders = computed(() => {
  const query = orderSearch.value.trim().toLowerCase()
  return visibleOrders.value
    .filter((order) => selectedBranch.value === 'all' || Number(order.branchId) === Number(selectedBranch.value))
    .filter((order) => {
      if (!query) return true
      return `${order.id} ${order.customerName} ${statuses[order.status]}`.toLowerCase().includes(query)
    })
    .sort((a, b) => new Date(b.createdAt) - new Date(a.createdAt))
})

const kitchenOrders = computed(() =>
  visibleOrders.value
    .filter((order) => ['new', 'cooking', 'ready'].includes(order.status))
    .sort((a, b) => new Date(a.createdAt) - new Date(b.createdAt)),
)

const completedOrders = computed(() => visibleOrders.value.filter((order) => order.status === 'completed'))
const revenue = computed(() => completedOrders.value.reduce((sum, order) => sum + calculateOrderTotal(order), 0))
const avgCheck = computed(() => (completedOrders.value.length ? revenue.value / completedOrders.value.length : 0))
const activeOrdersCount = computed(() => visibleOrders.value.filter((order) => !['completed', 'canceled'].includes(order.status)).length)
const overdueOrdersCount = computed(() => kitchenOrders.value.filter((order) => isOverdue(order)).length)

const branchAnalytics = computed(() =>
  branches.value.map((branch) => {
    const branchOrders = completedOrders.value.filter((order) => Number(order.branchId) === Number(branch.id))
    const value = branchOrders.reduce((sum, order) => sum + calculateOrderTotal(order), 0)
    return {
      ...branch,
      value,
      orders: branchOrders.length,
      progress: Math.min(100, Math.round((value / Number(branch.plan || 1)) * 100)),
    }
  }),
)

const topItems = computed(() => {
  const result = new Map()
  for (const order of completedOrders.value) {
    for (const item of order.items) {
      const menuItem = findMenuItem(item.menuItemId)
      if (!menuItem) continue
      const current = result.get(menuItem.id) || { name: menuItem.name, quantity: 0, amount: 0 }
      current.quantity += item.quantity
      current.amount += item.quantity * itemPrice(item)
      result.set(menuItem.id, current)
    }
  }
  return [...result.values()].sort((a, b) => b.amount - a.amount).slice(0, 5)
})

onMounted(initApp)

async function initApp() {
  if (!token.value) {
    isLoading.value = false
    return
  }
  try {
    await loadProfile()
    await loadData()
  } catch (error) {
    logout()
    authError.value = 'Сессия истекла. Войдите заново.'
    console.error(error)
  }
}

async function loadProfile() {
  const response = await fetch(`${API_URL}/auth_me`, {
    headers: authHeaders(),
  })
  if (!response.ok) throw new Error(`auth_me: ${response.status}`)
  currentUser.value = normalizeAuthUser(await response.json())
}

async function submitAuth() {
  authError.value = ''
  isSaving.value = true
  try {
    const endpoint = authMode.value === 'login' ? 'auth' : 'register'
    const payload =
      authMode.value === 'login'
        ? { email: authForm.email, password: authForm.password }
        : {
            name: authForm.name,
            email: authForm.email,
            password: authForm.password,
            role: authForm.role,
            branchId: Number(authForm.branchId),
            isActive: true,
          }
    const response = await fetch(`${API_URL}/${endpoint}`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(payload),
    })
    if (!response.ok) throw new Error(`${endpoint}: ${response.status}`)
    const data = await response.json()
    token.value = data.token || data.accessToken || data.jwt || ''
    if (!token.value) throw new Error('Токен не найден в ответе сервера')
    localStorage.setItem('cafe_token', token.value)
    currentUser.value = normalizeAuthUser(data)
    if (!staff.value.some((person) => Number(person.id) === Number(currentUser.value.id))) {
      staff.value.push(currentUser.value)
    }
    await loadData()
  } catch (error) {
    authError.value =
      authMode.value === 'login'
        ? 'Не удалось войти. Проверьте почту и пароль.'
        : 'Не удалось зарегистрировать пользователя.'
    console.error(error)
  } finally {
    isSaving.value = false
  }
}

function normalizeAuthUser(data) {
  const user = data.data || data.user || data
  return {
    id: user.id,
    name: user.name || user.fullName || user.email || 'Сотрудник',
    email: user.email,
    role: user.role || 'cashier',
    branchId: Number(user.branchId || branches.value[0]?.id || 1),
    isActive: user.isActive ?? true,
  }
}

function logout() {
  localStorage.removeItem('cafe_token')
  token.value = ''
  currentUser.value = null
  activeSection.value = 'dashboard'
}

async function loadData() {
  isLoading.value = true
  apiError.value = ''
  try {
    const [loadedCategories, loadedMenu, loadedBranches, loadedUsers, loadedOrders, loadedItems, loadedShifts] = await Promise.all([
      apiGet('categories'),
      apiGet('menu_items'),
      apiGet('branches'),
      apiGet('users'),
      apiGet('orders'),
      apiGet('order_items'),
      apiGet('shifts').catch(() => []),
    ])

    categories.value = withFallback(loadedCategories, fallbackCategories)
    menu.value = withFallback(loadedMenu, fallbackMenu)
    branches.value = withFallback(loadedBranches, fallbackBranches)
    staff.value = withFallback(loadedUsers, fallbackStaff)
    if (currentUser.value && !staff.value.some((person) => Number(person.id) === Number(currentUser.value.id))) {
      staff.value.push(currentUser.value)
    }
    rawOrders.value = withFallback(loadedOrders, fallbackOrders)
    orderItems.value = withFallback(loadedItems, fallbackOrderItems)
    shifts.value = withFallback(loadedShifts, fallbackShifts)
    newOrder.branchId = currentUser.value?.branchId || branches.value[0]?.id || 1
    newOrder.cashierId = currentCashier.value?.id || 1
    apiState.value = 'Данные обновлены'
  } catch (error) {
    apiError.value = 'Не удалось получить данные с сервера, показаны локальные демо-данные.'
    apiState.value = 'Автономный режим'
    console.error(error)
  } finally {
    isLoading.value = false
  }
}

async function apiGet(resource) {
  const response = await fetch(`${API_URL}/${resource}`, {
    headers: authHeaders(),
  })
  if (!response.ok) throw new Error(`GET ${resource}: ${response.status}`)
  return response.json()
}

async function apiPost(resource, payload) {
  const response = await fetch(`${API_URL}/${resource}`, {
    method: 'POST',
    headers: authHeaders({ 'Content-Type': 'application/json' }),
    body: JSON.stringify(payload),
  })
  if (!response.ok) throw new Error(`POST ${resource}: ${response.status}`)
  return response.json()
}

async function apiPatch(resource, id, payload) {
  const response = await fetch(`${API_URL}/${resource}/${id}`, {
    method: 'PATCH',
    headers: authHeaders({ 'Content-Type': 'application/json' }),
    body: JSON.stringify(payload),
  })
  if (!response.ok) throw new Error(`PATCH ${resource}/${id}: ${response.status}`)
  return response.json()
}

function authHeaders(extra = {}) {
  return token.value ? { ...extra, Authorization: `Bearer ${token.value}` } : extra
}

function withFallback(value, fallback) {
  return Array.isArray(value) && value.length ? value : [...fallback]
}

function sortByOrder(a, b) {
  return Number(a.sortOrder || a.id) - Number(b.sortOrder || b.id)
}

function minutesAgo(value) {
  return new Date(Date.now() - value * 60 * 1000).toISOString()
}

function findMenuItem(id) {
  return menu.value.find((item) => Number(item.id) === Number(id))
}

function getCategoryName(id) {
  return categories.value.find((item) => Number(item.id) === Number(id))?.name || 'Без категории'
}

function getBranchName(id) {
  return branches.value.find((item) => Number(item.id) === Number(id))?.name || 'Не указано'
}

function getStaffName(id) {
  return staff.value.find((item) => Number(item.id) === Number(id))?.name || 'Сотрудник'
}

function roleLabel(role) {
  return {
    cashier: 'Кассир',
    cook: 'Повар',
    manager: 'Менеджер',
    admin: 'Администратор',
  }[role] || role || 'Сотрудник'
}

function itemPrice(item) {
  return Number(item.unitPrice || findMenuItem(item.menuItemId)?.price || 0)
}

function calculateOrderSubtotal(order) {
  return order.items.reduce((sum, item) => sum + itemPrice(item) * Number(item.quantity), 0)
}

function calculateOrderTotal(order) {
  if (order.id && order.total) return Number(order.total)
  return Math.round(calculateOrderSubtotal(order) * (1 - Number(order.discount || 0) / 100))
}

function formatCurrency(value) {
  return new Intl.NumberFormat('ru-RU', { style: 'currency', currency: 'RUB', maximumFractionDigits: 0 }).format(value || 0)
}

function formatTime(value) {
  return new Intl.DateTimeFormat('ru-RU', { hour: '2-digit', minute: '2-digit' }).format(new Date(value))
}

function orderAge(order) {
  return Math.max(1, Math.round((Date.now() - new Date(order.createdAt).getTime()) / 60000))
}

function orderNorm(order) {
  return Math.max(...order.items.map((item) => Number(item.cookNorm || findMenuItem(item.menuItemId)?.cookNorm || 1)), 1)
}

function isOverdue(order) {
  return ['new', 'cooking'].includes(order.status) && orderAge(order) > orderNorm(order)
}

function addItem(menuItem) {
  const existing = newOrder.items.find((item) => Number(item.menuItemId) === Number(menuItem.id))
  if (existing) {
    existing.quantity += 1
    return
  }
  newOrder.items.push({
    menuItemId: menuItem.id,
    quantity: 1,
    unitPrice: Number(menuItem.price),
    cookNorm: Number(menuItem.cookNorm),
  })
}

function changeQuantity(menuItemId, delta) {
  const item = newOrder.items.find((entry) => Number(entry.menuItemId) === Number(menuItemId))
  if (!item) return
  item.quantity += delta
  if (item.quantity <= 0) {
    newOrder.items = newOrder.items.filter((entry) => Number(entry.menuItemId) !== Number(menuItemId))
  }
}

async function createOrder() {
  if (!newOrder.items.length || isSaving.value) return
  if (!isAdmin.value && !activeShift.value) {
    apiError.value = 'Перед оформлением заказа откройте смену.'
    return
  }
  isSaving.value = true
  apiError.value = ''
  const createdAt = new Date().toISOString()
  const payload = {
    branchId: Number(newOrder.branchId),
    cashierId: Number(currentUser.value?.id || newOrder.cashierId),
    shiftId: activeShift.value?.id || null,
    customerName: newOrder.customerName || 'Гость',
    status: 'new',
    discount: Number(newOrder.discount),
    channel: newOrder.channel,
    total: orderTotal.value,
    createdAt,
    updatedAt: createdAt,
  }

  try {
    const savedOrder = await apiPost('orders', payload)
    const savedItems = await Promise.all(
      newOrder.items.map((item) =>
        apiPost('order_items', {
          orderId: savedOrder.id,
          menuItemId: Number(item.menuItemId),
          quantity: Number(item.quantity),
          unitPrice: Number(item.unitPrice),
          cookNorm: Number(item.cookNorm),
        }),
      ),
    )
    rawOrders.value.unshift(savedOrder)
    orderItems.value.push(...savedItems)
    resetOrderForm()
    activeSection.value = 'kds'
    apiState.value = 'Заказ сохранен'
  } catch (error) {
    apiError.value = 'Заказ не сохранен на сервере. Проверьте коллекции orders и order_items в Mokky.'
    console.error(error)
  } finally {
    isSaving.value = false
  }
}

function resetOrderForm() {
  newOrder.customerName = ''
  newOrder.discount = 0
  newOrder.items = []
}

async function openShift() {
  if (isSaving.value || activeShift.value || !currentUser.value) return
  isSaving.value = true
  apiError.value = ''
  const openedAt = new Date().toISOString()
  const payload = {
    userId: Number(currentUser.value.id),
    branchId: Number(currentUser.value.branchId || newOrder.branchId),
    openedAt,
    closedAt: null,
    status: 'open',
    revenue: 0,
    ordersCount: 0,
  }
  try {
    const saved = await apiPost('shifts', payload)
    shifts.value.unshift(saved)
    apiState.value = 'Смена открыта'
  } catch (error) {
    apiError.value = 'Смена не открыта на сервере. Создайте коллекцию shifts в Mokky.'
    console.error(error)
  } finally {
    isSaving.value = false
  }
}

async function closeShift() {
  if (isSaving.value || !activeShift.value) return
  isSaving.value = true
  apiError.value = ''
  const shift = activeShift.value
  const shiftOrders = orders.value.filter((order) => Number(order.shiftId) === Number(shift.id) || Number(order.cashierId) === Number(currentUser.value?.id))
  const payload = {
    closedAt: new Date().toISOString(),
    status: 'closed',
    revenue: shiftOrders.filter((order) => order.status === 'completed').reduce((sum, order) => sum + calculateOrderTotal(order), 0),
    ordersCount: shiftOrders.length,
  }
  try {
    const saved = await apiPatch('shifts', shift.id, payload)
    shifts.value = shifts.value.map((item) => (Number(item.id) === Number(shift.id) ? { ...item, ...saved } : item))
    apiState.value = 'Смена закрыта'
  } catch (error) {
    apiError.value = 'Смена не закрыта на сервере.'
    console.error(error)
  } finally {
    isSaving.value = false
  }
}

async function moveStatus(order) {
  if (!statusFlow[order.status] || isSaving.value) return
  await updateOrderStatus(order, statusFlow[order.status])
}

async function cancelOrder(order) {
  if (isSaving.value) return
  await updateOrderStatus(order, 'canceled')
}

async function updateOrderStatus(order, status) {
  isSaving.value = true
  apiError.value = ''
  const previous = rawOrders.value.find((item) => Number(item.id) === Number(order.id))
  const snapshot = previous ? { ...previous } : null
  if (previous) {
    previous.status = status
    previous.updatedAt = new Date().toISOString()
  }
  try {
    const saved = await apiPatch('orders', order.id, {
      status,
      updatedAt: previous?.updatedAt || new Date().toISOString(),
    })
    rawOrders.value = rawOrders.value.map((item) => (Number(item.id) === Number(order.id) ? { ...item, ...saved } : item))
    apiState.value = 'Статус обновлен'
  } catch (error) {
    if (snapshot) rawOrders.value = rawOrders.value.map((item) => (Number(item.id) === Number(order.id) ? snapshot : item))
    apiError.value = 'Статус не обновлен на сервере.'
    console.error(error)
  } finally {
    isSaving.value = false
  }
}

async function addMenuItem() {
  if (!menuDraft.name.trim() || isSaving.value) return
  isSaving.value = true
  apiError.value = ''
  const payload = {
    name: menuDraft.name.trim(),
    categoryId: Number(menuDraft.categoryId),
    price: Number(menuDraft.price),
    cookNorm: Number(menuDraft.cookNorm),
    active: true,
    description: '',
    imageUrl: '',
  }

  try {
    const saved = await apiPost('menu_items', payload)
    menu.value.push(saved)
    menuDraft.name = ''
    menuDraft.price = 250
    menuDraft.cookNorm = 8
    apiState.value = 'Меню обновлено'
  } catch (error) {
    apiError.value = 'Позиция меню не сохранена на сервере.'
    console.error(error)
  } finally {
    isSaving.value = false
  }
}

async function toggleMenuItem(item) {
  if (isSaving.value) return
  const previous = item.active
  item.active = !item.active
  isSaving.value = true
  apiError.value = ''
  try {
    await apiPatch('menu_items', item.id, { active: item.active })
    apiState.value = 'Меню обновлено'
  } catch (error) {
    item.active = previous
    apiError.value = 'Статус позиции меню не обновлен на сервере.'
    console.error(error)
  } finally {
    isSaving.value = false
  }
}
</script>

<template>
  <div v-if="!currentUser" class="auth-page">
    <section class="auth-card">
      <div class="auth-hero">
        <p class="eyebrow">Добро пожаловать</p>
        <h1>Cafe Control</h1>
        <span>Рабочее место для кассы, кухни и управляющего сетью кафе.</span>
      </div>

      <form class="auth-form" @submit.prevent="submitAuth">
        <div class="auth-tabs">
          <button type="button" :class="{ active: authMode === 'login' }" @click="authMode = 'login'">Вход</button>
          <button type="button" :class="{ active: authMode === 'register' }" @click="authMode = 'register'">Регистрация</button>
        </div>

        <label v-if="authMode === 'register'">
          Имя сотрудника
          <input v-model="authForm.name" type="text" placeholder="Анна Соколова" />
        </label>
        <label>
          Почта
          <input v-model="authForm.email" type="email" placeholder="user@cafe.ru" required />
        </label>
        <label>
          Пароль
          <input v-model="authForm.password" type="password" placeholder="Введите пароль" required />
        </label>
        <div v-if="authMode === 'register'" class="form-grid compact">
          <label>
            Роль
            <select v-model="authForm.role">
              <option value="cashier">Кассир</option>
              <option value="cook">Повар</option>
              <option value="manager">Менеджер</option>
              <option value="admin">Администратор</option>
            </select>
          </label>
          <label>
            Точка
            <select v-model="authForm.branchId">
              <option v-for="branch in branches" :key="branch.id" :value="branch.id">{{ branch.name }}</option>
            </select>
          </label>
        </div>

        <div v-if="authError" class="notice">{{ authError }}</div>
        <button class="primary-action" type="submit" :disabled="isSaving">
          {{ isSaving ? 'Проверяем...' : authMode === 'login' ? 'Войти в систему' : 'Создать пользователя' }}
        </button>
      </form>
    </section>
  </div>

  <div v-else class="app-shell">
    <aside class="sidebar">
      <div class="brand">
        <div class="brand-mark">CC</div>
        <div>
          <p>Кофейня</p>
          <strong>Cafe Control</strong>
        </div>
      </div>

      <nav class="navigation" aria-label="Основная навигация">
        <button
          v-for="section in sections"
          :key="section.id"
          type="button"
          :class="{ active: activeSection === section.id }"
          @click="activeSection = section.id"
        >
          {{ section.label }}
        </button>
      </nav>

      <div class="operator-card">
        <span>{{ activeShift ? 'Смена открыта' : 'Смена закрыта' }}</span>
        <strong>{{ currentUser.name }}</strong>
        <small>{{ roleLabel(currentUser.role) }}, {{ getBranchName(currentUser.branchId) }}</small>
        <button v-if="!activeShift" class="primary-action small full" type="button" :disabled="isSaving" @click="openShift">
          Открыть смену
        </button>
        <button v-else class="secondary-action full" type="button" :disabled="isSaving" @click="closeShift">
          Закрыть смену
        </button>
        <button class="link-button exit-button" type="button" @click="logout">Выйти</button>
      </div>
    </aside>

    <main class="workspace">
      <section class="topbar">
        <div>
          <p class="eyebrow">Единая рабочая зона сети</p>
          <h1>Заказы, кухня и аналитика кафе в одном окне</h1>
        </div>
        <div class="sync-card">
          <span>{{ isLoading ? 'Загрузка' : 'Сервер' }}</span>
          <strong>{{ apiState }}</strong>
        </div>
      </section>

      <div v-if="apiError" class="notice">
        {{ apiError }}
      </div>

      <section class="shift-strip">
        <div>
          <span>{{ isAdmin ? 'Режим администратора' : 'Личная смена' }}</span>
          <strong>{{ isAdmin ? 'Видны все точки, сотрудники и заказы' : 'Показаны только ваши заказы и смены' }}</strong>
        </div>
        <div>
          <span>Статус смены</span>
          <strong>{{ activeShift ? `Открыта с ${formatTime(activeShift.openedAt)}` : 'Не открыта' }}</strong>
        </div>
        <button v-if="!activeShift" class="primary-action small" type="button" :disabled="isSaving" @click="openShift">
          Открыть смену
        </button>
        <button v-else class="secondary-action" type="button" :disabled="isSaving" @click="closeShift">
          Закрыть смену
        </button>
      </section>

      <section v-if="activeSection === 'dashboard'" class="view">
        <div class="kpi-grid">
          <article class="metric">
            <span>Выручка</span>
            <strong>{{ formatCurrency(revenue) }}</strong>
            <small>по закрытым заказам</small>
          </article>
          <article class="metric">
            <span>Активные заказы</span>
            <strong>{{ activeOrdersCount }}</strong>
            <small>новые, в работе и готовые</small>
          </article>
          <article class="metric">
            <span>Средний чек</span>
            <strong>{{ formatCurrency(avgCheck) }}</strong>
            <small>за текущий день</small>
          </article>
          <article class="metric warning">
            <span>Просрочено</span>
            <strong>{{ overdueOrdersCount }}</strong>
            <small>превышен норматив кухни</small>
          </article>
        </div>

        <div class="dashboard-grid">
          <article class="panel">
            <div class="panel-head">
              <div>
                <p class="eyebrow">Финансы</p>
                <h2>Выручка по точкам</h2>
              </div>
            </div>
            <div class="branch-list">
              <div v-for="branch in branchAnalytics" :key="branch.id" class="branch-row">
                <div>
                  <strong>{{ branch.name }}</strong>
                  <span>{{ branch.orders }} заказов, план {{ formatCurrency(branch.plan) }}</span>
                </div>
                <b>{{ formatCurrency(branch.value) }}</b>
                <div class="progress" aria-hidden="true">
                  <i :style="{ width: `${branch.progress}%` }"></i>
                </div>
              </div>
            </div>
          </article>

          <article class="panel">
            <div class="panel-head">
              <div>
                <p class="eyebrow">Популярное</p>
                <h2>Что чаще берут гости</h2>
              </div>
            </div>
            <div class="top-list">
              <div v-for="item in topItems" :key="item.name" class="top-item">
                <span>{{ item.name }}</span>
                <strong>{{ item.quantity }} шт.</strong>
                <small>{{ formatCurrency(item.amount) }}</small>
              </div>
            </div>
          </article>
        </div>

        <article class="panel">
          <div class="panel-head">
            <div>
              <p class="eyebrow">Смены</p>
              <h2>{{ isAdmin ? 'История смен сотрудников' : 'Мои смены' }}</h2>
            </div>
          </div>
          <div class="shift-list">
            <div v-for="shift in currentUserShifts.slice(0, 5)" :key="shift.id" class="shift-row">
              <div>
                <strong>{{ getStaffName(shift.userId) }}</strong>
                <span>{{ getBranchName(shift.branchId) }} · {{ formatTime(shift.openedAt) }}</span>
              </div>
              <b>{{ shift.status === 'open' ? 'Открыта' : 'Закрыта' }}</b>
              <strong>{{ formatCurrency(shift.revenue) }}</strong>
            </div>
          </div>
        </article>
      </section>

      <section v-if="activeSection === 'orders'" class="view two-columns">
        <article class="panel order-builder">
          <div class="panel-head">
            <div>
              <p class="eyebrow">Касса</p>
              <h2>Новый заказ</h2>
            </div>
            <strong>{{ formatCurrency(orderTotal) }}</strong>
          </div>

          <div class="form-grid">
            <label>
              Точка
              <select v-model="newOrder.branchId">
                <option v-for="branch in branches" :key="branch.id" :value="branch.id">{{ branch.name }}</option>
              </select>
            </label>
            <label>
              Канал
              <select v-model="newOrder.channel">
                <option>Зал</option>
                <option>Самовывоз</option>
                <option>Доставка</option>
              </select>
            </label>
            <label>
              Клиент
              <input v-model="newOrder.customerName" type="text" placeholder="Имя или номер стола" />
            </label>
            <label>
              Скидка, %
              <input v-model.number="newOrder.discount" type="number" min="0" max="50" />
            </label>
          </div>

          <div class="chips">
            <button
              v-for="name in categoryNames"
              :key="name"
              type="button"
              :class="{ active: selectedCategory === name }"
              @click="selectedCategory = name"
            >
              {{ name }}
            </button>
          </div>

          <div class="menu-grid">
            <button v-for="item in filteredMenu" :key="item.id" type="button" class="menu-card" @click="addItem(item)">
              <span>{{ getCategoryName(item.categoryId) }}</span>
              <strong>{{ item.name }}</strong>
              <small>{{ formatCurrency(item.price) }} · {{ item.cookNorm }} мин</small>
            </button>
          </div>
        </article>

        <article class="panel receipt">
          <div class="panel-head">
            <div>
              <p class="eyebrow">Чек</p>
              <h2>Состав заказа</h2>
            </div>
          </div>
          <div v-if="!newOrder.items.length" class="empty-state">Выберите позиции меню для оформления заказа.</div>
          <div v-else class="receipt-list">
            <div v-for="item in newOrder.items" :key="item.menuItemId" class="receipt-row">
              <div>
                <strong>{{ findMenuItem(item.menuItemId)?.name }}</strong>
                <span>{{ formatCurrency(itemPrice(item)) }}</span>
              </div>
              <div class="stepper">
                <button type="button" @click="changeQuantity(item.menuItemId, -1)">-</button>
                <b>{{ item.quantity }}</b>
                <button type="button" @click="changeQuantity(item.menuItemId, 1)">+</button>
              </div>
            </div>
          </div>
          <div class="receipt-total">
            <span>Итого к оплате</span>
            <strong>{{ formatCurrency(orderTotal) }}</strong>
          </div>
          <button class="primary-action" type="button" :disabled="!newOrder.items.length || isSaving || (!isAdmin && !activeShift)" @click="createOrder">
            {{ !isAdmin && !activeShift ? 'Сначала откройте смену' : isSaving ? 'Сохраняем...' : 'Передать на кухню' }}
          </button>
        </article>
      </section>

      <section v-if="activeSection === 'kds'" class="view">
        <div class="panel-head page-head">
          <div>
            <p class="eyebrow">Кухня</p>
            <h2>Очередь приготовления</h2>
          </div>
        </div>
        <div class="kds-grid">
          <article v-for="order in kitchenOrders" :key="order.id" class="kds-card" :class="{ overdue: isOverdue(order) }">
            <div class="kds-card-head">
              <div>
                <strong>Заказ #{{ order.id }}</strong>
                <span>{{ order.customerName }} · {{ order.channel }}</span>
              </div>
              <b :class="['status', order.status]">{{ statuses[order.status] }}</b>
            </div>
            <ul>
              <li v-for="item in order.items" :key="item.menuItemId">
                {{ findMenuItem(item.menuItemId)?.name }} x {{ item.quantity }}
              </li>
            </ul>
            <div class="kds-meta">
              <span>Создан {{ formatTime(order.createdAt) }}</span>
              <span>{{ orderAge(order) }} / {{ orderNorm(order) }} мин</span>
            </div>
            <div class="actions">
              <button type="button" class="secondary-action" :disabled="isSaving" @click="cancelOrder(order)">Отменить</button>
              <button v-if="statusFlow[order.status]" type="button" class="primary-action small" :disabled="isSaving" @click="moveStatus(order)">
                {{ order.status === 'new' ? 'В работу' : order.status === 'cooking' ? 'Готов' : 'Закрыть' }}
              </button>
            </div>
          </article>
        </div>
      </section>

      <section v-if="activeSection === 'menu'" class="view two-columns">
        <article class="panel">
          <div class="panel-head">
            <div>
              <p class="eyebrow">Ассортимент</p>
              <h2>Меню кафе</h2>
            </div>
          </div>
          <div class="table">
            <div class="table-row table-head">
              <span>Позиция</span>
              <span>Категория</span>
              <span>Цена</span>
              <span>Норматив</span>
              <span>Статус</span>
            </div>
            <div v-for="item in menu" :key="item.id" class="table-row">
              <strong>{{ item.name }}</strong>
              <span>{{ getCategoryName(item.categoryId) }}</span>
              <span>{{ formatCurrency(item.price) }}</span>
              <span>{{ item.cookNorm }} мин</span>
              <button type="button" class="link-button" :disabled="isSaving" @click="toggleMenuItem(item)">
                {{ item.active ? 'В продаже' : 'Скрыта' }}
              </button>
            </div>
          </div>
        </article>

        <article class="panel">
          <div class="panel-head">
            <div>
              <p class="eyebrow">Новая карточка</p>
              <h2>Добавить позицию</h2>
            </div>
          </div>
          <div class="form-stack">
            <label>
              Название
              <input v-model="menuDraft.name" type="text" placeholder="Например, Латте соленая карамель" />
            </label>
            <label>
              Категория
              <select v-model="menuDraft.categoryId">
                <option v-for="category in categories" :key="category.id" :value="category.id">{{ category.name }}</option>
              </select>
            </label>
            <label>
              Цена
              <input v-model.number="menuDraft.price" type="number" min="1" />
            </label>
            <label>
              Норматив приготовления, мин
              <input v-model.number="menuDraft.cookNorm" type="number" min="1" />
            </label>
            <button class="primary-action" type="button" :disabled="isSaving" @click="addMenuItem">
              {{ isSaving ? 'Сохраняем...' : 'Добавить в меню' }}
            </button>
          </div>
        </article>
      </section>

      <section v-if="activeSection === 'branches'" class="view">
        <div class="dashboard-grid">
          <article class="panel">
            <div class="panel-head">
              <div>
                <p class="eyebrow">Адреса</p>
                <h2>Точки сети</h2>
              </div>
            </div>
            <div class="branch-cards">
              <div v-for="branch in branchAnalytics" :key="branch.id" class="branch-card">
                <strong>{{ branch.name }}</strong>
                <span>{{ branch.address }}</span>
                <small>План выполнен на {{ branch.progress }}%</small>
              </div>
            </div>
          </article>

          <article class="panel">
            <div class="panel-head">
              <div>
                <p class="eyebrow">Персонал</p>
                <h2>Команда смены</h2>
              </div>
            </div>
            <div class="staff-list">
              <div v-for="person in staff" :key="person.id" class="staff-row">
                <div>
                  <strong>{{ person.name }}</strong>
                  <span>{{ getBranchName(person.branchId) }}</span>
                </div>
                <b>{{ roleLabel(person.role) }}</b>
              </div>
            </div>
          </article>
        </div>
      </section>

      <section v-if="activeSection === 'orders'" class="view">
        <article class="panel">
          <div class="panel-head">
            <div>
              <p class="eyebrow">История</p>
              <h2>Журнал заказов</h2>
            </div>
            <div class="filters">
              <select v-model="selectedBranch">
                <option value="all">Все точки</option>
                <option v-for="branch in branches" :key="branch.id" :value="branch.id">{{ branch.name }}</option>
              </select>
              <input v-model="orderSearch" type="search" placeholder="Поиск по номеру, клиенту, статусу" />
            </div>
          </div>
          <div class="orders-list">
            <div v-for="order in selectedOrders" :key="order.id" class="order-row">
              <div>
                <strong>#{{ order.id }} · {{ order.customerName }}</strong>
                <span>{{ getBranchName(order.branchId) }} · {{ formatTime(order.createdAt) }}</span>
              </div>
              <b :class="['status', order.status]">{{ statuses[order.status] }}</b>
              <strong>{{ formatCurrency(calculateOrderTotal(order)) }}</strong>
            </div>
          </div>
        </article>
      </section>
    </main>
  </div>
</template>
