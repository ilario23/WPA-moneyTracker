<template>
  <div>
    <van-divider>{{ t('bulkImport.title') }}</van-divider>

    <van-uploader
      accept=".csv"
      :max-count="1"
      :show-upload-list="false"
      :upload-text="csvFile ? csvFile.name : t('bulkImport.selectCsv')"
      @after-read="onAfterRead"
      @change="onUploaderChange"
    />
    <!-- Debug fallback: native input to verify parsing works outside van-uploader -->
    <div style="margin-top: 12px">
      <label style="font-size: 0.9rem; color: var(--van-text-color-2)"
        >Debug:
      </label>
      <input type="file" accept=".csv" @change="onPlainInputChange" />
    </div>
    <div v-if="missingColumns.length > 0" class="error">
      <p>
        {{ t('bulkImport.missingColumns') }}:
        <span style="color: red">{{ missingColumns.join(', ') }}</span>
      </p>
    </div>
    <div v-if="importEntries.length > 0">
      <van-divider>{{ t('bulkImport.entriesToImport') }}</van-divider>
      <div class="flex flex-col gap-12px">
        <van-card
          v-for="(entry, idx) in importEntries"
          :key="idx"
          class="transaction-card"
          :class="{
            'non-euro':
              entry.currency && entry.currency.toUpperCase() !== 'EUR',
          }"
          :title="entry.description || '—'"
        >
          <template #desc>
            <div class="desc-row">
              <div class="date">{{ entry.startedDate }}</div>
              <div class="currency">
                <van-icon
                  v-if="
                    entry.currency && entry.currency.toUpperCase() !== 'EUR'
                  "
                  size="16"
                  class="warn-icon"
                >
                  <div class="i-carbon:warning-alt" />
                </van-icon>
                <small>{{ (entry.currency || '').toUpperCase() }}</small>
              </div>
            </div>
          </template>

          <template #price>
            <div class="amount">
              {{ entry.amountToImport }}
              {{
                entry.currency && entry.currency.toUpperCase() === 'EUR'
                  ? '€'
                  : ''
              }}
            </div>
          </template>

          <template #footer>
            <div
              style="
                display: flex;
                justify-content: flex-end;
                gap: 8px;
                align-items: center;
              "
            >
              <van-button
                icon="delete-o"
                size="small"
                type="danger"
                plain
                round
                @click.stop="discardEntry(idx)"
                :aria-label="t('bulkImport.discard')"
              />
            </div>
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

function onAfterRead(fileOrObj: any) {
  // van-uploader passes either an object { file } or the File directly depending on props
  console.log('[bulk-import] onAfterRead payload:', fileOrObj);
  const f = fileOrObj && fileOrObj.file ? fileOrObj.file : fileOrObj;
  if (f && f instanceof File) {
    csvFile.value = f;
    showNotify({type: 'primary', message: t('bulkImport.reading')});
    parseCSVFile(f);
  } else if (
    fileOrObj &&
    fileOrObj.content &&
    typeof fileOrObj.content === 'string'
  ) {
    console.log('[bulk-import] onAfterRead content string provided');
    // in case uploader returns content directly
    parseCSVText(fileOrObj.content);
  }
}

function onUploaderChange(payload: any) {
  // generic change event from van-uploader — log for debugging
  console.log('[bulk-import] uploader change event:', payload);
}

function onPlainInputChange(e: Event) {
  console.log('[bulk-import] plain input change', e);
  const files = (e.target as HTMLInputElement).files;
  if (files && files.length > 0) {
    const f = files[0];
    csvFile.value = f;
    showNotify({type: 'primary', message: t('bulkImport.reading')});
    parseCSVFile(f);
  }
}

function parseCSVFile(file: File) {
  const reader = new FileReader();
  reader.onload = (event) => {
    const text = event.target?.result as string;
    parseCSVText(text);
  };
  reader.onerror = (err) => {
    console.error('[bulk-import] FileReader error', err);
    showNotify({type: 'danger', message: t('bulkImport.invalidCSV')});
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
  // Notifica avvenuto parsing file
  if (importEntries.value.length > 0) {
    showNotify({type: 'success', message: t('bulkImport.fileLoaded')});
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

<style scoped>
.error {
  color: var(--van-danger-color);
  margin: 1em 0;
}
.transaction-card {
  margin-bottom: 8px;
}
.transaction-card.non-euro {
  border: 1px solid var(--van-danger-color);
  box-shadow: 0 6px 18px rgba(255, 0, 0, 0.08);
}
.desc-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.date {
  color: var(--van-text-color-2);
}
.warn-icon {
  color: var(--van-danger-color);
  margin-right: 6px;
}
.amount {
  font-weight: 600;
}
</style>

<route lang="json5">
{name: 'bulk-import', meta: {title: 'Bulk Import', i18n: 'menus.bulkImport'}}
</route>
