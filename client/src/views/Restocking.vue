<template>
  <div class="restocking">
    <div class="page-header">
      <h2>{{ t('restocking.title') }}</h2>
    </div>

    <!-- Budget Controls Card -->
    <div class="card budget-card">
      <div class="budget-header">
        <label class="budget-label">{{ t('restocking.budgetLabel') }}</label>
        <span class="budget-amount">{{ formatCurrency(budget) }}</span>
      </div>
      <input
        type="range"
        class="budget-slider"
        min="0"
        max="500000"
        step="1000"
        v-model.number="budget"
        :style="sliderStyle"
      />
      <div class="budget-stats">
        <span class="budget-stat">
          <span class="stat-label-inline">{{ t('restocking.remainingBudget') }}:</span>
          <span :class="['stat-value-inline', remainingBudget < 0 ? 'negative' : 'positive']">
            {{ formatCurrency(remainingBudget) }}
          </span>
        </span>
        <span class="budget-divider">|</span>
        <span class="budget-stat">
          <span class="stat-label-inline">{{ t('restocking.itemsSelected') }}:</span>
          <span class="stat-value-inline">{{ recommendedItems.length }}</span>
        </span>
      </div>
    </div>

    <!-- Recommended Items Card -->
    <div class="card">
      <div class="card-header">
        <h3 class="card-title">{{ t('restocking.recommendedItems') }}</h3>
      </div>

      <div v-if="loading" class="loading">{{ t('common.loading') }}</div>

      <div v-else-if="recommendedItems.length === 0" class="empty-state">
        {{ t('restocking.noItemsInBudget') }}
      </div>

      <div v-else>
        <div class="table-container">
          <table class="restocking-table">
            <thead>
              <tr>
                <th>{{ t('restocking.sku') }}</th>
                <th>{{ t('restocking.itemName') }}</th>
                <th>{{ t('restocking.trend') }}</th>
                <th class="col-number">{{ t('restocking.quantity') }}</th>
                <th class="col-number">{{ t('restocking.unitCost') }}</th>
                <th class="col-number">{{ t('restocking.total') }}</th>
                <th class="col-action"></th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendedItems" :key="item.forecast.item_sku">
                <td><code class="sku-code">{{ item.forecast.item_sku }}</code></td>
                <td>{{ item.forecast.item_name }}</td>
                <td>
                  <span :class="['badge', item.forecast.trend]">
                    {{ item.forecast.trend }}
                  </span>
                </td>
                <td class="col-number">{{ item.qty.toLocaleString() }}</td>
                <td class="col-number">{{ formatCurrency(item.inventoryItem.unit_cost) }}</td>
                <td class="col-number"><strong>{{ formatCurrency(item.totalCost) }}</strong></td>
                <td class="col-action">
                  <button class="btn-remove" @click="removeItem(item.forecast.item_sku)">
                    {{ t('restocking.remove') }}
                  </button>
                </td>
              </tr>
            </tbody>
            <tfoot>
              <tr class="total-row">
                <td colspan="5" class="total-label">Total</td>
                <td class="col-number total-value">
                  <strong>{{ formatCurrency(totalCost) }}</strong>
                </td>
                <td></td>
              </tr>
            </tfoot>
          </table>
        </div>

        <div class="table-actions">
          <button
            class="btn-primary"
            @click="placeOrder"
            :disabled="submitting || recommendedItems.length === 0"
          >
            {{ submitting ? 'Placing Order...' : t('restocking.placeOrder') }}
          </button>
        </div>
      </div>

      <!-- Place Order button when no items -->
      <div v-if="!loading && recommendedItems.length === 0" class="table-actions">
        <button class="btn-primary" disabled>
          {{ t('restocking.placeOrder') }}
        </button>
      </div>
    </div>

    <!-- Success Banner -->
    <div v-if="successMessage" class="banner banner-success">
      <span class="banner-icon">
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
          <circle cx="8" cy="8" r="7" stroke="#166534" stroke-width="1.5"/>
          <path d="M5 8l2 2 4-4" stroke="#166534" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
      </span>
      <span>{{ t('restocking.orderPlaced') }}: {{ successMessage }}</span>
    </div>

    <!-- Error Banner -->
    <div v-if="errorMessage" class="banner banner-error">
      <span>{{ errorMessage }}</span>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'
import { useI18n } from '../composables/useI18n'

const TREND_PRIORITY = { increasing: 0, stable: 1, decreasing: 2 }

export default {
  name: 'Restocking',
  setup() {
    const { t, currentCurrency } = useI18n()

    // State
    const budget = ref(50000)
    const allForecasts = ref([])
    const allInventory = ref([])
    const loading = ref(false)
    const submitting = ref(false)
    const successMessage = ref(null)
    const errorMessage = ref(null)
    const removedSkus = ref(new Set())

    // Currency formatter
    const formatCurrency = (value) => {
      return value.toLocaleString(
        currentCurrency.value === 'JPY' ? 'ja-JP' : 'en-US',
        {
          style: 'currency',
          currency: currentCurrency.value,
          maximumFractionDigits: currentCurrency.value === 'JPY' ? 0 : 2
        }
      )
    }

    // Date formatter
    const formatDate = (isoString) => {
      return new Date(isoString).toLocaleDateString('en-US', {
        year: 'numeric',
        month: 'short',
        day: 'numeric'
      })
    }

    // Slider fill style
    const sliderStyle = computed(() => {
      const pct = (budget.value / 500000) * 100
      return {
        background: `linear-gradient(to right, #2563eb 0%, #2563eb ${pct}%, #e2e8f0 ${pct}%, #e2e8f0 100%)`
      }
    })

    // Recommendation algorithm
    const recommendedItems = computed(() => {
      if (allForecasts.value.length === 0 || allInventory.value.length === 0) return []

      // Build a map of inventory by SKU
      const inventoryMap = {}
      for (const item of allInventory.value) {
        inventoryMap[item.sku] = item
      }

      // Join forecasts with inventory items, filter unmatched
      const joined = allForecasts.value
        .filter(f => inventoryMap[f.item_sku] && !removedSkus.value.has(f.item_sku))
        .map(f => ({ forecast: f, inventoryItem: inventoryMap[f.item_sku] }))

      // Sort by trend priority, then by demand gap descending
      joined.sort((a, b) => {
        const trendDiff =
          (TREND_PRIORITY[a.forecast.trend] ?? 3) -
          (TREND_PRIORITY[b.forecast.trend] ?? 3)
        if (trendDiff !== 0) return trendDiff
        const gapA = (a.forecast.forecasted_demand ?? 0) - (a.forecast.current_demand ?? 0)
        const gapB = (b.forecast.forecasted_demand ?? 0) - (b.forecast.current_demand ?? 0)
        return gapB - gapA
      })

      // Greedy budget allocation
      const selected = []
      let remaining = budget.value

      for (const { forecast, inventoryItem } of joined) {
        const unitCost = inventoryItem.unit_cost ?? 0
        if (unitCost <= 0) continue

        const demandGap = (forecast.forecasted_demand ?? 0) - (forecast.current_demand ?? 0)
        const reorderGap = (inventoryItem.reorder_point ?? 0) - (inventoryItem.quantity_on_hand ?? 0)
        const qty = Math.max(demandGap, reorderGap, 1)
        const cost = qty * unitCost

        if (cost <= remaining) {
          selected.push({ forecast, inventoryItem, qty, totalCost: cost })
          remaining -= cost
        } else {
          const partialQty = Math.floor(remaining / unitCost)
          if (partialQty >= 1) {
            selected.push({
              forecast,
              inventoryItem,
              qty: partialQty,
              totalCost: partialQty * unitCost
            })
            remaining -= partialQty * unitCost
          }
        }
      }

      return selected
    })

    const totalCost = computed(() =>
      recommendedItems.value.reduce((sum, item) => sum + item.totalCost, 0)
    )

    const remainingBudget = computed(() => budget.value - totalCost.value)

    // Remove a specific item from recommendations
    const removeItem = (sku) => {
      removedSkus.value = new Set([...removedSkus.value, sku])
    }

    // Load data
    const loadData = async () => {
      loading.value = true
      errorMessage.value = null
      try {
        const [forecasts, inventory] = await Promise.all([
          api.getDemandForecasts(),
          api.getInventory()
        ])
        allForecasts.value = forecasts
        allInventory.value = inventory
      } catch (err) {
        errorMessage.value = 'Failed to load data. Please refresh and try again.'
        console.error('Restocking load error:', err)
      } finally {
        loading.value = false
      }
    }

    // Place order
    const placeOrder = async () => {
      submitting.value = true
      errorMessage.value = null
      try {
        const items = recommendedItems.value.map(r => ({
          sku: r.forecast.item_sku,
          name: r.forecast.item_name,
          quantity: r.qty,
          unit_price: r.inventoryItem.unit_cost
        }))
        const result = await api.submitOrder({
          customer: 'Catalyst Components (Internal)',
          items,
          lead_time_days: 14
        })
        successMessage.value = `${result.order_number} — ${t('restocking.estimatedDelivery')}: ${formatDate(result.expected_delivery)}`
        setTimeout(() => { successMessage.value = null }, 5000)
        budget.value = 50000
        removedSkus.value = new Set()
      } catch (e) {
        errorMessage.value = 'Failed to place order. Please try again.'
        console.error('Place order error:', e)
      } finally {
        submitting.value = false
      }
    }

    onMounted(loadData)

    return {
      t,
      budget,
      loading,
      submitting,
      successMessage,
      errorMessage,
      recommendedItems,
      totalCost,
      remainingBudget,
      sliderStyle,
      formatCurrency,
      formatDate,
      removeItem,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  padding: 0;
}

/* Budget Card */
.budget-card {
  margin-bottom: 1.25rem;
}

.budget-header {
  display: flex;
  align-items: baseline;
  gap: 1rem;
  margin-bottom: 1rem;
}

.budget-label {
  font-size: 1.125rem;
  font-weight: 600;
  color: #0f172a;
}

.budget-amount {
  font-size: 1.75rem;
  font-weight: 700;
  color: #2563eb;
  letter-spacing: -0.025em;
}

/* Range slider */
.budget-slider {
  width: 100%;
  height: 6px;
  border-radius: 3px;
  outline: none;
  cursor: pointer;
  appearance: none;
  -webkit-appearance: none;
  border: none;
  margin-bottom: 0.875rem;
}

.budget-slider::-webkit-slider-thumb {
  -webkit-appearance: none;
  appearance: none;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid #ffffff;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
  transition: transform 0.1s ease;
}

.budget-slider::-webkit-slider-thumb:hover {
  transform: scale(1.15);
}

.budget-slider::-moz-range-thumb {
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background: #2563eb;
  cursor: pointer;
  border: 2px solid #ffffff;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.2);
}

.budget-stats {
  display: flex;
  align-items: center;
  gap: 1rem;
  font-size: 0.875rem;
}

.budget-stat {
  display: flex;
  align-items: center;
  gap: 0.375rem;
}

.stat-label-inline {
  color: #64748b;
  font-weight: 500;
}

.stat-value-inline {
  font-weight: 600;
  color: #0f172a;
}

.stat-value-inline.positive {
  color: #059669;
}

.stat-value-inline.negative {
  color: #dc2626;
}

.budget-divider {
  color: #e2e8f0;
  font-size: 1rem;
}

/* Table */
.restocking-table {
  width: 100%;
  border-collapse: collapse;
  table-layout: auto;
}

.col-number {
  text-align: right;
}

.col-action {
  width: 80px;
  text-align: right;
}

.sku-code {
  font-family: 'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, monospace;
  font-size: 0.813rem;
  background: #f1f5f9;
  padding: 0.125rem 0.375rem;
  border-radius: 4px;
  color: #475569;
}

/* Total row */
.total-row td {
  border-top: 2px solid #e2e8f0;
  padding-top: 0.75rem;
  padding-bottom: 0.75rem;
}

.total-label {
  text-align: right;
  font-weight: 600;
  color: #64748b;
  font-size: 0.875rem;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

.total-value {
  font-size: 1rem;
}

/* Table Actions */
.table-actions {
  display: flex;
  justify-content: flex-end;
  padding-top: 1rem;
  margin-top: 0.5rem;
  border-top: 1px solid #f1f5f9;
}

/* Buttons */
.btn-primary {
  background: #2563eb;
  color: #ffffff;
  border: none;
  border-radius: 8px;
  padding: 0.625rem 1.25rem;
  font-size: 0.875rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.15s ease, opacity 0.15s ease;
}

.btn-primary:hover:not(:disabled) {
  background: #1d4ed8;
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-remove {
  background: transparent;
  color: #64748b;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  padding: 0.25rem 0.625rem;
  font-size: 0.75rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.15s ease;
}

.btn-remove:hover {
  color: #dc2626;
  border-color: #fecaca;
  background: #fef2f2;
}

/* Empty state */
.empty-state {
  padding: 2.5rem 1rem;
  text-align: center;
  color: #94a3b8;
  font-size: 0.938rem;
}

/* Banners */
.banner {
  display: flex;
  align-items: center;
  gap: 0.625rem;
  padding: 0.875rem 1.25rem;
  border-radius: 10px;
  font-size: 0.875rem;
  font-weight: 500;
  margin-bottom: 1.25rem;
}

.banner-success {
  background: #dcfce7;
  border: 1px solid #bbf7d0;
  color: #166534;
}

.banner-error {
  background: #fef2f2;
  border: 1px solid #fecaca;
  color: #991b1b;
}

.banner-icon {
  display: flex;
  align-items: center;
  flex-shrink: 0;
}
</style>
