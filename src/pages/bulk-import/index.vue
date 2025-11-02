<script setup lang="ts">
import {ref} from 'vue';
import {useI18n} from 'vue-i18n';
import {showNotify} from 'vant';

const {t} = useI18n();

const csvFile = ref<File | null>(null);
const csvRows = ref<any[]>([]);
const missingColumns = ref<string[]>([]);
const requiredColumns = [
  'Started Date',
  'Description',
  'Amount',
  'Fee',
  'Currency',
  'State',
];
const importEntries = ref<any[]>([]);

function handleFileChange(e: Event) {
  const files = (e.target as HTMLInputElement).files;
  if (files && files.length > 0) {
    csvFile.value = files[0];
    parseCSVFile(csvFile.value);
  }
}

function parseCSVFile(file: File) {
  const reader = new FileReader();
  reader.onload = (event) => {
    const text = event.target?.result as string;
    parseCSVText(text);
  };
  reader.readAsText(file);
}

function parseCSVText(text: string) {
  const lines = text.split(/\r?\n/).filter(Boolean);
  if (lines.length < 2) {
    showNotify({type: 'danger', message: t('bulkImport.invalidCSV')});
    return;
  }
  const headers = lines[0].split(',').map((h) => h.trim());
  missingColumns.value = requiredColumns.filter(
    (col) => !headers.includes(col)
  );
  if (missingColumns.value.length > 0) {
    showNotify({
      type: 'danger',
      message:
        t('bulkImport.missingColumns') + ': ' + missingColumns.value.join(', '),
    });
    csvRows.value = [];
    importEntries.value = [];
    return;
  }
  const rows = lines.slice(1).map((line) => {
    const values = line.split(',');
    const row: Record<string, string> = {};
    headers.forEach((h, i) => {
      row[h] = values[i]?.trim() || '';
    });
    return row;
  });
  csvRows.value = rows;
  // helper: normalize date string by stripping time and converting common formats to YYYY-MM-DD
  function normalizeCsvDate(input: string) {
    if (!input) return '';
    // remove time portion (split on space or T)
    const datePart = input.split(' ')[0].split('T')[0];
    // If uses slashes, assume DD/MM/YYYY -> convert to YYYY-MM-DD
    if (datePart.includes('/')) {
      const parts = datePart.split('/');
      if (parts.length === 3) {
        const [d, m, y] = parts;
        return `${y.padStart(4, '0')}-${m.padStart(2, '0')}-${d.padStart(
          2,
          '0'
        )}`;
      }
    }
    // If uses dashes, try to detect YYYY-MM-DD or DD-MM-YYYY
    if (datePart.includes('-')) {
      const parts = datePart.split('-');
      if (parts.length === 3) {
        // if first part has length 4, assume YYYY-MM-DD
        if (parts[0].length === 4) return datePart;
        // otherwise assume DD-MM-YYYY
        const [d, m, y] = parts;
        return `${y.padStart(4, '0')}-${m.padStart(2, '0')}-${d.padStart(
          2,
          '0'
        )}`;
      }
    }
    // fallback: return original datePart
    return datePart;
  }

  importEntries.value = rows
    .filter((row) => row['State'] === 'COMPLETED')
    .map((row) => ({
      startedDate: normalizeCsvDate(row['Started Date']),
      description: row['Description'],
      amount: row['Amount'],
      fee: row['Fee'],
      currency: row['Currency'],
      state: row['State'],
      amountToImport: (
        parseFloat(row['Amount'] || '0') + parseFloat(row['Fee'] || '0')
      ).toFixed(2),
    }));

  // Notifica se almeno una entry ha currency diversa da EUR
  if (
    importEntries.value.length > 0 &&
    importEntries.value.some(
      (e) => e.currency && e.currency.toUpperCase() !== 'EUR'
    )
  ) {
    showNotify({
      type: 'warning',
      message: t('bulkImport.currencyWarning'),
    });
  }
}

function discardEntry(idx: number) {
  importEntries.value.splice(idx, 1);
}

function addAllEntries() {
  if (!importEntries.value.length) return;
  // Prepara una copia delle entry con amountToImport sempre positivo
  const entriesToImport = importEntries.value.map((entry) => ({
    ...entry,
    amountToImport: Math.abs(parseFloat(entry.amountToImport)).toFixed(2),
  }));
  sessionStorage.setItem('bulkImportEntries', JSON.stringify(entriesToImport));
  window.location.href = '/add-transaction?bulkImport=1';
}
</script>

<template>
  <div>
    <h2>{{ t('bulkImport.title') }}</h2>
    <input type="file" accept=".csv" @change="handleFileChange" />
    <div v-if="missingColumns.length > 0" class="error">
      <p>
        {{ t('bulkImport.missingColumns') }}:
        <span style="color: red">{{ missingColumns.join(', ') }}</span>
      </p>
    </div>
    <div v-if="importEntries.length > 0">
      <h3>{{ t('bulkImport.entriesToImport') || 'Spese da importare' }}</h3>
      <div class="flex flex-col gap-12px">
        <van-card
          v-for="(entry, idx) in importEntries"
          :key="idx"
          :price="entry.amountToImport"
          :desc="entry.description"
          currency="€"
          class="transaction-card"
        >
          <template #title>
            <div class="flex items-center justify-between w-full">
              <span class="font-bold">{{ entry.description || '—' }}</span>
              <van-tag plain>{{ entry.startedDate }}</van-tag>
            </div>
          </template>
          <template #thumb>
            <div
              class="category-indicator"
              style="
                width: 4px;
                height: 36px;
                background: #eee;
                border-radius: 2px;
                margin-right: 8px;
                display: inline-block;
              "
            ></div>
            <div
              class="category-icon ml-8px"
              style="color: #ccc; font-size: 36px; display: inline-block"
            >
              <van-icon name="question-o" />
            </div>
          </template>
          <template #right>
            <van-button
              icon="delete-o"
              size="small"
              type="danger"
              plain
              round
              style="margin-left: 8px"
              @click.stop="discardEntry(idx)"
              :aria-label="t('bulkImport.discard')"
            />
          </template>
        </van-card>
      </div>
      <div style="display: flex; justify-content: flex-end; margin-top: 24px">
        <van-button
          type="primary"
          size="large"
          :disabled="importEntries.length === 0"
          @click="addAllEntries"
        >
          {{ t('bulkImport.addAll') }}
        </van-button>
      </div>
      <div
        v-if="importEntries.length === 0"
        style="margin-top: 2em; color: var(--van-text-color-2)"
      >
        {{ t('bulkImport.noEntries') }}
      </div>
    </div>
  </div>
</template>

<style scoped>
.error {
  color: var(--van-danger-color);
  margin: 1em 0;
}
.import-entry {
  /* Vant cell already styled, but you can add custom tweaks here if needed */
}
</style>

<route lang="json5">
{name: 'bulk-import', meta: {title: 'Bulk Import', i18n: 'menus.bulkImport'}}
</route>
