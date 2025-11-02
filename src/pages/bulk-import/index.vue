<template>
  <div>
    <!-- Nota sul file -->
    <div
      v-if="!fileName"
      class="mb-2 text-gray-500 van-hairline--bottom p-2 rounded-md items-center justify-center flex"
    >
      {{ t('bulkImport.revolutNote') }}
    </div>

    <!-- Pulsante upload + nome file -->
    <div class="flex justify-center items-center gap-3 mb-4">
      <van-button icon="plus" type="primary" @click="triggerFileInput">
        {{ t('bulkImport.selectCsv') }}
      </van-button>
      <span v-if="fileName" class="file-name text-gray-700 font-medium">{{
        fileName
      }}</span>

      <input
        ref="fileInput"
        type="file"
        accept=".csv,.xlsx,.xls"
        style="display: none"
        @change="onFileChange"
      />
    </div>

    <!-- Messaggio errori colonne mancanti -->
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
import * as XLSX from 'xlsx';

const {t} = useI18n();

const fileInput = ref<HTMLInputElement | null>(null);
const fileName = ref<string>('');
const missingColumns = ref<string[]>([]);
const importEntries = ref<any[]>([]);

// colonne supportate multi-lingua
const supportedColumns: Record<string, string[]> = {
  startedDate: ['Started Date', 'Data di inizio'],
  description: ['Description', 'Descrizione'],
  amount: ['Amount', 'Importo'],
  fee: ['Fee', 'Costo'],
  currency: ['Currency', 'Valuta'],
  state: ['State', 'State'],
};

// --- Funzioni ---
function triggerFileInput() {
  fileInput.value?.click();
}

function onFileChange(e: Event) {
  const files = (e.target as HTMLInputElement).files;
  if (!files || files.length === 0) return;

  const f = files[0];
  fileName.value = f.name;

  if (f.name.endsWith('.csv')) {
    showNotify({type: 'primary', message: t('bulkImport.reading')});
    parseCSVFile(f);
  } else if (f.name.endsWith('.xlsx') || f.name.endsWith('.xls')) {
    showNotify({type: 'primary', message: t('bulkImport.reading')});
    parseXLSXFile(f);
  } else {
    showNotify({type: 'danger', message: 'Formato file non supportato'});
  }
}

// --- Normalizzazione intestazioni ---
function normalizeHeader(h: string) {
  return h.trim().toLowerCase().normalize('NFKD').replace(/\s+/g, '');
}

// --- CSV ---
function parseCSVFile(file: File) {
  const reader = new FileReader();
  reader.onload = (event) => {
    const text = event.target?.result as string;
    const rows = parseCSVText(text);
    processRows(rows);
  };
  reader.readAsText(file);
}

function parseCSVText(text: string) {
  const lines = text.split(/\r?\n/).filter(Boolean);
  if (lines.length < 2) return [];
  const headers = lines[0].split(',').map((h) => h.trim());
  const rows = lines.slice(1).map((line) => {
    const values = line.split(',');
    const row: Record<string, string> = {};
    headers.forEach((h, i) => {
      row[h] = values[i]?.trim() || '';
    });
    return row;
  });
  return rows;
}

// --- XLSX ---
function parseXLSXFile(file: File) {
  const reader = new FileReader();
  reader.onload = (e) => {
    const data = new Uint8Array(e.target?.result as ArrayBuffer);
    const workbook = XLSX.read(data, {type: 'array'});
    const sheetName = workbook.SheetNames[0];
    const sheet = workbook.Sheets[sheetName];
    const rows: any[] = XLSX.utils.sheet_to_json(sheet, {defval: ''});
    processRows(rows);
  };
  reader.readAsArrayBuffer(file);
}

// --- Normalizzazione date ---
function normalizeCsvDate(input: any) {
  if (!input) return '';
  if (input instanceof Date) return input.toISOString().split('T')[0];
  if (!isNaN(Number(input))) {
    const jsDate = XLSX.SSF.parse_date_code(Number(input));
    if (jsDate) {
      return `${jsDate.y}-${String(jsDate.m).padStart(2, '0')}-${String(
        jsDate.d
      ).padStart(2, '0')}`;
    }
  }
  const datePart = input.toString().split(' ')[0].split('T')[0];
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

// --- Elaborazione righe ---
function processRows(rows: any[]) {
  if (rows.length === 0) return;

  let csvHeaders = Object.keys(rows[0]);

  // 🔹 Caso speciale: tutte le intestazioni sono in un'unica cella (es. XLSX italiano)
  if (csvHeaders.length === 1 && csvHeaders[0].includes(',')) {
    csvHeaders = csvHeaders[0].split(',').map((h) => h.trim());
    // riscrivi le righe: ogni riga diventa array di valori
    rows = rows.map((r) => {
      const firstCell = Object.values(r)[0] as string; // cast esplicito a string
      const values = firstCell.split(',');
      const newRow: Record<string, string> = {};
      csvHeaders.forEach((h, i) => (newRow[h] = (values[i] || '').trim()));
      return newRow;
    });
  }

  console.log('Headers letti dal file:', csvHeaders);

  // mappa header CSV/XLSX -> campo interno
  const headerMap: Record<string, string> = {};
  csvHeaders.forEach((h) => {
    const nh = normalizeHeader(h);
    for (const key in supportedColumns) {
      if (supportedColumns[key].some((col) => normalizeHeader(col) === nh)) {
        headerMap[key] = h;
        break;
      }
    }
  });

  missingColumns.value = Object.keys(supportedColumns).filter(
    (k) => !headerMap[k]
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

  const validEntries: any[] = [];
  const discardedEntries: any[] = [];

  rows.forEach((row, i) => {
    const startedDateRaw = row[headerMap.startedDate];
    const startedDate = normalizeCsvDate(startedDateRaw);
    const description = (row[headerMap.description] || '').toString().trim();
    const amountStr = row[headerMap.amount];
    const amountNum = Number(amountStr);
    const feeNum = Number(row[headerMap.fee] || 0);
    const currency = (row[headerMap.currency] || '').toString().trim();
    const stateRaw = (row[headerMap.state] || '')
      .toString()
      .trim()
      .toUpperCase();
    const isCompleted = stateRaw === 'COMPLETED' || stateRaw === 'COMPLETATO';

    if (!startedDate || !description || isNaN(amountNum) || !isCompleted) {
      console.warn(`[bulk-import] RIGA SCARTATA #${i + 2}`, {
        startedDateRaw,
        startedDate,
        description,
        amountStr,
        amountNum,
        feeNum,
        currency,
        stateRaw,
        isCompleted,
      });
      discardedEntries.push({index: i + 2, row});
      return;
    }

    validEntries.push({
      startedDate,
      description,
      amount: amountNum.toFixed(2),
      fee: feeNum.toFixed(2),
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
    console.warn('[bulk-import] righe scartate:', discardedEntries);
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

// --- Utils ---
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
}
</style>

<route lang="json5">
{name: 'bulk-import', meta: {title: 'Bulk Import', i18n: 'menus.bulkImport'}}
</route>
