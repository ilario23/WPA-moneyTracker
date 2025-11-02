<template>
  <div>
    <div class="flex justify-center items-center gap-3 mb-4">
      <van-button icon="plus" type="primary" @click="triggerFileInput">
        {{ t('bulkImport.selectCsv') }}
      </van-button>
      <!-- Nome file caricato -->
      <span v-if="csvFileName" class="file-name">{{ csvFileName }}</span>

      <!-- Input file nascosto -->
      <input
        ref="fileInput"
        type="file"
        accept=".csv"
        style="display: none"
        @change="onPlainInputChange"
      />
    </div>

    <!-- Messaggio di errore per colonne mancanti -->
    <div v-if="missingColumns.length > 0" class="error">
      <p>
        {{ t('bulkImport.missingColumns') }}:
        <span style="color: red">{{ missingColumns.join(', ') }}</span>
      </p>
    </div>

    <!-- Lista delle entry importabili -->
    <div v-if="importEntries.length > 0">
      <van-divider>{{ t('bulkImport.entriesToImport') }}</van-divider>
      <div class="flex flex-col gap-12px">
        <van-card
          v-for="(entry, idx) in importEntries"
          :key="idx"
          class="transaction-card shadow-[0_2px_8px_rgba(0,0,0,0.1)]"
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
    </div>
  </div>
</template>

<script setup lang="ts">
import {ref} from 'vue';
import {useI18n} from 'vue-i18n';
import {showNotify} from 'vant';

const {t} = useI18n();

const fileInput = ref<HTMLInputElement | null>(null);
const csvFile = ref<File | null>(null);
const csvFileName = ref<string>('');
const csvRows = ref<any[]>([]);
const missingColumns = ref<string[]>([]);
const importEntries = ref<any[]>([]);

// --- 🔹 colonne supportate multi-lingua ---
const supportedColumns: Record<string, string[]> = {
  startedDate: ['Started Date', 'Data Inizio', 'Data'],
  description: ['Description', 'Descrizione'],
  amount: ['Amount', 'Importo'],
  fee: ['Fee', 'Commissione'],
  currency: ['Currency', 'Valuta'],
  state: ['State', 'Stato'],
};

function triggerFileInput() {
  fileInput.value?.click();
}

function onPlainInputChange(e: Event) {
  const files = (e.target as HTMLInputElement).files;
  if (files && files.length > 0) {
    const f = files[0];
    csvFile.value = f;
    csvFileName.value = f.name;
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

  // --- mappa colonna CSV -> campo interno ---
  const headerMap: Record<string, string> = {};
  headers.forEach((h) => {
    for (const key in supportedColumns) {
      if (supportedColumns[key].includes(h)) {
        headerMap[key] = h;
        break;
      }
    }
  });

  // --- colonne mancanti ---
  missingColumns.value = Object.keys(supportedColumns).filter(
    (key) => !headerMap[key]
  );
  if (missingColumns.value.length > 0) {
    showNotify({
      type: 'danger',
      message:
        t('bulkImport.missingColumns') + ': ' + missingColumns.value.join(', '),
    });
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

  function normalizeCsvDate(input: string) {
    if (!input) return '';
    const datePart = input.split(' ')[0].split('T')[0];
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
    if (datePart.includes('-')) {
      const parts = datePart.split('-');
      if (parts.length === 3) {
        if (parts[0].length === 4) return datePart;
        const [d, m, y] = parts;
        return `${y.padStart(4, '0')}-${m.padStart(2, '0')}-${d.padStart(
          2,
          '0'
        )}`;
      }
    }
    return datePart;
  }

  // --- FILTRO RIGHE VALIDE ---
  const validEntries: any[] = [];
  const discardedEntries: any[] = [];

  rows.forEach((row, i) => {
    const startedDate = row[headerMap.startedDate]?.trim();
    const description = row[headerMap.description]?.trim();
    const amountStr = row[headerMap.amount]?.trim();
    const feeStr = row[headerMap.fee]?.trim() || '0';
    const currency = row[headerMap.currency]?.trim();
    const stateRaw = row[headerMap.state]?.trim().toUpperCase();

    const amountNum = parseFloat(amountStr);
    const feeNum = parseFloat(feeStr);

    const isCompleted = stateRaw === 'COMPLETED' || stateRaw === 'COMPLETATO';

    if (!startedDate || !description || isNaN(amountNum) || !isCompleted) {
      discardedEntries.push({index: i + 2, row});
      return;
    }

    validEntries.push({
      startedDate: normalizeCsvDate(startedDate),
      description,
      amount: amountStr,
      fee: feeStr,
      currency,
      state: stateRaw,
      amountToImport: (amountNum + feeNum).toFixed(2),
    });
  });

  importEntries.value = validEntries;

  if (discardedEntries.length > 0) {
    showNotify({
      type: 'warning',
      message: t('bulkImport.discardedRows', {count: discardedEntries.length}),
    });
    console.warn('[bulk-import] discarded rows:', discardedEntries);
  }

  if (
    importEntries.value.some(
      (e) => e.currency && e.currency.toUpperCase() !== 'EUR'
    )
  ) {
    showNotify({type: 'warning', message: t('bulkImport.currencyWarning')});
  }

  if (importEntries.value.length > 0) {
    showNotify({type: 'success', message: t('bulkImport.fileLoaded')});
  }
}

function discardEntry(idx: number) {
  importEntries.value.splice(idx, 1);
}

function addAllEntries() {
  if (!importEntries.value.length) return;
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
  border-radius: 12px;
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
.file-name {
  font-size: 0.9rem;
  color: var(--van-text-color-2);

  font-style: italic;
  max-width: 220px;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}
</style>

<route lang="json5">
{name: 'bulk-import', meta: {title: 'Bulk Import', i18n: 'menus.bulkImport'}}
</route>
