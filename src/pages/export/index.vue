<template>
  <div class="export-page p-4">
    <!-- Header -->
    <van-cell-group inset class="mb-4 mt-4">
      <van-cell 
        size="large"
        :title="t('export.title')" 
        :label="t('export.description')"
      >
        <template #title>
          <span>{{ t('export.title') }}</span>
        </template>
      </van-cell>
    </van-cell-group>

    <!-- Export Info Card -->
    <van-cell-group inset class="mb-4">
      <van-cell :title="t('export.categories')" :value="stats.categories.toString()" />
      <van-cell :title="t('export.transactions')" :value="stats.transactions.toString()" />
      <van-cell :title="t('export.recurringExpenses')" :value="stats.recurringExpenses.toString()" />
      <van-cell v-if="stats.yearsIncluded.length > 0" :title="t('export.yearsIncluded')" :value="stats.yearsIncluded.join(', ')" />
    </van-cell-group>

    <!-- Warning Notice -->
    <van-notice-bar
      v-if="!isLoading && !exportError"
      left-icon="info-o"
      :text="t('export.notice')"
      class="mb-4"
    />

    <!-- Error Notice -->
    <van-notice-bar
      v-if="exportError"
      type="danger"
      left-icon="warning-o"
      :text="exportError"
      class="mb-4"
    />

    <!-- Export Button -->
    <div class="flex justify-center">
      <van-button
        type="primary"
        size="large"
        :loading="isLoading"
        :disabled="isLoading || stats.categories === 0"
        @click="handleExport"
        block
      >
        <template #icon>
          <div class="i-carbon:Download mr-2" />
        </template>
        {{ isLoading ? t('export.exporting') : t('export.downloadButton') }}
      </van-button>
    </div>

    <!-- Success Message -->
    <div v-if="exportSuccess" class="mt-4 p-4 bg-green-50 border border-green-200 rounded-md">
      <div class="flex items-center gap-2 text-green-800">
        <div class="i-carbon:CheckmarkFilled" />
        <span class="font-medium">{{ t('export.success') }}</span>
      </div>
      <p class="text-green-700">{{ t('export.successDesc') }}</p>
    </div>
  </div>
</template>

<script setup lang="ts">
import {ref, onMounted} from 'vue';
import {useI18n} from 'vue-i18n';
import {showNotify, showDialog} from 'vant';
import {AUTH} from '@/config/firebase';
import {UserCategories} from '@/api/database/modules/subcollections/user.categories';
import {UserTransactions} from '@/api/database/modules/subcollections/user.transactions';
import {UserRecurringExpenses} from '@/api/database/modules/subcollections/user.recurringExpenses';
import type {Category, CategoryWithType} from '@/types/category';
import type {Transaction} from '@/types/transaction';
import type {RecurringExpenseDefinition} from '@/types/recurringExpense';

const {t} = useI18n();

const isLoading = ref(false);
const exportError = ref('');
const exportSuccess = ref(false);

const stats = ref({
  categories: 0,
  transactions: 0,
  recurringExpenses: 0,
  yearsIncluded: [] as string[],
});

// Load statistics on mount
onMounted(async () => {
  await loadStats();
});

async function loadStats() {
  const user = AUTH.currentUser;
  if (!user) {
    exportError.value = t('export.notLoggedIn');
    return;
  }

  try {
    isLoading.value = true;
    exportError.value = '';

    // Get categories
    const categories = await UserCategories.getCategoriesWithType(user.uid);
    stats.value.categories = categories.length;

    // Get all years with transactions
    const currentYear = new Date().getFullYear();
    const startYear = 2020; // Adjust based on your needs
    const years: string[] = [];
    let totalTransactions = 0;

    for (let year = startYear; year <= currentYear; year++) {
      try {
        const transactions = await UserTransactions.getUserTransactionsByYear(
          user.uid,
          year.toString()
        );
        if (transactions.length > 0) {
          years.push(year.toString());
          totalTransactions += transactions.length;
        }
      } catch (error) {
        console.warn(`No transactions found for year ${year}`);
      }
    }

    stats.value.transactions = totalTransactions;
    stats.value.yearsIncluded = years;

    // Get recurring expenses
    const recurringExpenses = await UserRecurringExpenses.getActiveRecurringExpenses(user.uid);
    stats.value.recurringExpenses = recurringExpenses.length;
  } catch (error) {
    console.error('Error loading stats:', error);
    exportError.value = t('export.loadError');
  } finally {
    isLoading.value = false;
  }
}

async function handleExport() {
  const user = AUTH.currentUser;
  if (!user) {
    showNotify({type: 'danger', message: t('export.notLoggedIn')});
    return;
  }

  try {
    isLoading.value = true;
    exportError.value = '';
    exportSuccess.value = false;

    // 1. Fetch all categories with type information
    const categoriesWithType: CategoryWithType[] = await UserCategories.getCategoriesWithType(user.uid);

    // 2. Fetch all transactions from all years
    const allTransactions: Array<Transaction & {year: string}> = [];
    for (const year of stats.value.yearsIncluded) {
      const yearTransactions = await UserTransactions.getUserTransactionsByYear(
        user.uid,
        year
      );
      allTransactions.push(
        ...yearTransactions.map((t) => ({...t, year}))
      );
    }

    // 3. Fetch all recurring expenses
    const recurringExpenses = await UserRecurringExpenses.getActiveRecurringExpenses(user.uid);

    // 4. Build export data structure
    const exportData = {
      exportDate: new Date().toISOString(),
      version: '1.0',
      source: 'vue-firebase-expense-tracker',
      userId: user.uid,
      data: {
        categories: categoriesWithType.map((cat) => ({
          id: cat.id,
          title: cat.title,
          color: cat.color || '#6366f1',
          icon: cat.icon || 'wallet',
          budget: cat.budget || null,
          parentCategoryId: cat.parentCategoryId || null,
          excludeFromStat: cat.excludeFromStat || false,
          active: cat.active,
          type: cat.type, // 1=expense, 2=income, 3=investment
        })),
        transactions: allTransactions.map((tx) => ({
          id: tx.id,
          amount: tx.amount,
          categoryId: tx.categoryId,
          timestamp: tx.timestamp,
          description: tx.description || '',
          year: tx.year,
        })),
        recurringExpenses: recurringExpenses.map((re) => ({
          id: re.id,
          amount: re.amount,
          categoryId: re.categoryId,
          description: re.description || '',
          frequency: re.frequency,
          startDate: re.startDate,
          nextOccurrence: re.nextOccurrence,
          isActive: re.isActive,
        })),
      },
      stats: {
        totalCategories: categoriesWithType.length,
        totalTransactions: allTransactions.length,
        totalRecurringExpenses: recurringExpenses.length,
        yearsIncluded: stats.value.yearsIncluded,
      },
    };

    // 5. Create and download JSON file
    const jsonString = JSON.stringify(exportData, null, 2);
    const blob = new Blob([jsonString], {type: 'application/json'});
    const url = URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    link.download = `expense-tracker-export-${new Date().toISOString().split('T')[0]}.json`;
    document.body.appendChild(link);
    link.click();
    document.body.removeChild(link);
    URL.revokeObjectURL(url);

    exportSuccess.value = true;
    showDialog({
      title: t('export.success'),
      message: `${t('export.successDesc')}\n\n` +
        `${t('export.categories')}: ${categoriesWithType.length}\n` +
        `${t('export.transactions')}: ${allTransactions.length}\n` +
        `${t('export.recurringExpenses')}: ${recurringExpenses.length}`,
      theme: 'round-button',
    });
  } catch (error: any) {
    console.error('Export error:', error);
    exportError.value = error.message || t('export.error');
    showNotify({
      type: 'danger',
      message: t('export.error'),
    });
  } finally {
    isLoading.value = false;
  }
}
</script>

<style scoped>
.export-page {
  padding-bottom: 60px;
}
</style>

<route lang="json5">
{
  name: 'export',
  meta: {
    title: 'Export',
    i18n: 'menus.exportData',
  },
}
</route>
