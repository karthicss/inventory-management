<template>
  <div class="restocking">
    <div class="page-header">
      <h2>Restocking Planner</h2>
      <p>Review demand forecasts and generate a restocking order within your budget.</p>
    </div>

    <div class="card budget-card">
      <div class="card-header">
        <h3 class="card-title">Budget</h3>
        <span class="budget-display">${{ budget.toLocaleString() }}</span>
      </div>
      <div class="slider-row">
        <span class="slider-label">$0</span>
        <input
          type="range"
          min="0"
          max="200000"
          step="1000"
          v-model.number="budget"
          class="budget-slider"
        />
        <span class="slider-label">$200,000</span>
      </div>
    </div>

    <div v-if="loading" class="loading">Loading demand forecasts...</div>
    <div v-else-if="error" class="error">{{ error }}</div>
    <div v-else>
      <div class="card">
        <div class="card-header">
          <h3 class="card-title">
            Recommended Restocking Items ({{ recommendedItems.length }})
          </h3>
          <span class="cost-summary">
            Estimated Cost:
            <strong>${{ totalCost.toLocaleString() }}</strong>
            / ${{ budget.toLocaleString() }} budget
          </span>
        </div>

        <div v-if="recommendedItems.length === 0" class="empty-state">
          <p>No restocking needed — all items are adequately stocked, or the budget is too low to cover any candidate items.</p>
        </div>

        <div v-else class="table-container">
          <table>
            <thead>
              <tr>
                <th>Item Name</th>
                <th>SKU</th>
                <th>Trend</th>
                <th>Stock on Hand</th>
                <th>Forecasted Demand</th>
                <th>Restock Qty</th>
                <th>Unit Cost</th>
                <th>Subtotal</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="item in recommendedItems" :key="item.item_sku">
                <td><strong>{{ item.item_name }}</strong></td>
                <td class="sku-cell">{{ item.item_sku }}</td>
                <td>
                  <span :class="['badge', item.trend]">{{ item.trend }}</span>
                </td>
                <td>{{ item.stock_on_hand.toLocaleString() }}</td>
                <td>{{ item.forecasted_demand.toLocaleString() }}</td>
                <td><strong>{{ item.restock_qty.toLocaleString() }}</strong></td>
                <td>${{ item.unit_cost.toFixed(2) }}</td>
                <td><strong>${{ item.subtotal.toLocaleString() }}</strong></td>
              </tr>
            </tbody>
          </table>
        </div>

        <div class="card-footer">
          <div class="footer-messages">
            <span v-if="orderSuccess" class="inline-success">
              Order submitted — check the Orders tab for tracking.
            </span>
            <span v-if="orderError" class="inline-error">{{ orderError }}</span>
          </div>
          <button
            class="place-order-btn"
            :disabled="submitting || orderSuccess || recommendedItems.length === 0"
            @click="placeOrder"
          >
            {{ submitting ? 'Submitting...' : 'Place Order' }}
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, computed, onMounted } from 'vue'
import { api } from '../api'

const TREND_ORDER = { increasing: 0, stable: 1, decreasing: 2 }

export default {
  name: 'Restocking',
  setup() {
    const budget = ref(50000)
    const forecasts = ref([])
    const loading = ref(true)
    const error = ref(null)
    const submitting = ref(false)
    const orderSuccess = ref(false)
    const orderError = ref(null)

    const candidateItems = computed(() => {
      return forecasts.value
        .filter(f => f.forecasted_demand > f.stock_on_hand && f.unit_cost != null)
        .map(f => ({
          ...f,
          restock_qty: f.forecasted_demand - f.stock_on_hand,
          subtotal: (f.forecasted_demand - f.stock_on_hand) * f.unit_cost
        }))
        .sort((a, b) => {
          const trendDiff = (TREND_ORDER[a.trend] ?? 3) - (TREND_ORDER[b.trend] ?? 3)
          if (trendDiff !== 0) return trendDiff
          return b.restock_qty - a.restock_qty
        })
    })

    const recommendedItems = computed(() => {
      let remaining = budget.value
      const selected = []
      for (const item of candidateItems.value) {
        if (item.subtotal <= remaining) {
          selected.push(item)
          remaining -= item.subtotal
        }
      }
      return selected
    })

    const totalCost = computed(() => {
      return recommendedItems.value.reduce((sum, item) => sum + item.subtotal, 0)
    })

    const loadForecasts = async () => {
      loading.value = true
      error.value = null
      try {
        forecasts.value = await api.getDemandForecasts()
      } catch (err) {
        error.value = 'Failed to load demand forecasts.'
        console.error(err)
      } finally {
        loading.value = false
      }
    }

    const placeOrder = async () => {
      submitting.value = true
      orderError.value = null
      try {
        const items = recommendedItems.value.map(item => ({
          sku: item.item_sku,
          name: item.item_name,
          quantity: item.restock_qty,
          unit_cost: item.unit_cost,
          subtotal: item.subtotal
        }))
        await api.createRestockingOrder({ items, total_cost: totalCost.value })
        orderSuccess.value = true
      } catch (err) {
        orderError.value = 'Failed to submit order. Please try again.'
        console.error(err)
      } finally {
        submitting.value = false
      }
    }

    onMounted(loadForecasts)

    return {
      budget,
      loading,
      error,
      submitting,
      orderSuccess,
      orderError,
      recommendedItems,
      totalCost,
      placeOrder
    }
  }
}
</script>

<style scoped>
.restocking {
  padding: 0;
}

.budget-card .card-header {
  margin-bottom: 0.75rem;
}

.budget-display {
  font-size: 1.5rem;
  font-weight: 700;
  color: #2563eb;
}

.slider-row {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.slider-label {
  font-size: 0.813rem;
  color: #64748b;
  white-space: nowrap;
}

.budget-slider {
  flex: 1;
  height: 6px;
  accent-color: #2563eb;
  cursor: pointer;
}

.cost-summary {
  font-size: 0.938rem;
  color: #64748b;
}

.cost-summary strong {
  color: #0f172a;
}

.sku-cell {
  font-family: monospace;
  font-size: 0.813rem;
  color: #64748b;
}

.empty-state {
  padding: 3rem 1.5rem;
  text-align: center;
  color: #64748b;
  font-size: 0.938rem;
}

.card-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 1rem;
  margin-top: 1rem;
  border-top: 1px solid #e2e8f0;
}

.footer-messages {
  flex: 1;
}

.inline-success {
  font-size: 0.875rem;
  color: #065f46;
  background: #d1fae5;
  padding: 0.375rem 0.75rem;
  border-radius: 6px;
  font-weight: 500;
}

.inline-error {
  font-size: 0.875rem;
  color: #991b1b;
  background: #fecaca;
  padding: 0.375rem 0.75rem;
  border-radius: 6px;
  font-weight: 500;
}

.place-order-btn {
  background: #2563eb;
  color: white;
  border: none;
  padding: 0.75rem 2rem;
  border-radius: 8px;
  font-size: 0.938rem;
  font-weight: 600;
  cursor: pointer;
  transition: background 0.2s;
}

.place-order-btn:hover:not(:disabled) {
  background: #1d4ed8;
}

.place-order-btn:disabled {
  background: #94a3b8;
  cursor: not-allowed;
}
</style>
