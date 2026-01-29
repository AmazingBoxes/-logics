<script setup>
import { ref, computed } from 'vue'
import { evaluate } from 'mathjs'

const createDefaultWindow = () => ({
  sillW: 0, sillL: 0, winW: 0, winH: 0, blockW: 0, blockH: 0, slopeW: 0, woodFormula: 0
});

const windowsList = ref ([
  createDefaultWindow()]
  );

const activeIndex = ref (0);

const currentWindow = computed(() => windowsList.value[activeIndex.value]);

const roundObjectValues = (obj) => {
  return Object.fromEntries(
    Object.entries(obj).map(([key, val]) => [key, Number(val.toFixed(4))])
  );
};

const calculateWindowsillArea  = (width, length) => length * width;

const calculateWindowArea      = (width, height) => height * width;

const calculateWindowSlopeArea = (width, blockPerimeter) => blockPerimeter * width;

const calculateBlockPerimeter  = (width, height) => (width + height) * 2;

const calculateAreaOfWoodeParts = (formula) => {
    try {
        const cleanFormula = String(formula).replace(',', '.').replace(/[^-+*/.()\d]/g, "");

        if (!/\d/.test(cleanFormula)) return 0;
        const result = evaluate(cleanFormula);
        const numericResult = Number(result);
        return isFinite(numericResult) ? numericResult : 0;
    } catch (err) {
        return 0;
    }
};

const getFullWindowReport = (window) => {
    const windowsillArea   = calculateWindowsillArea(window.sillW || 0, window.sillL || 0);
    const windowArea       = calculateWindowArea(window.winW || 0, window.winH || 0);
    const blockPerimeter   = calculateBlockPerimeter(window.blockW || 0, window.blockH || 0);
    const windowSlopeArea  = calculateWindowSlopeArea(window.slopeW || 0, blockPerimeter || 0);
    const areaOfWoodeParts = calculateAreaOfWoodeParts(window.woodFormula || 0);
    const glazingArea      = (windowArea - areaOfWoodeParts) || 0;

    const notRounded = {
        windowsillArea,
        windowArea,
        windowSlopeArea,
        blockPerimeter,
        areaOfWoodeParts,
        glazingArea
    };
  return roundObjectValues(notRounded);
};

const activeWindowReport = computed(() => getFullWindowReport(currentWindow.value));

// windowsList.value.push(getFullWindowReport(0.33, 1.45, 1.3, 1.15, 1.36, 1.15, 0.27, 0.4695)); //
// windowsList.value.push(getFullWindowReport(0.33, 1.43, 1.34, 1.44, 1.40, 1.48, 0.28, 0.536)); // 
// windowsList.value.push(getFullWindowReport(0.34, 1.91, 1.72, 1.46, 1.73, 1.46, 0.3, 0.6014)); //
// windowsList.value.push(getFullWindowReport(0.34, 1.32, 1.16, 1.77, 1.18, 1.78, 0.29, 0.5726)); //

const addNewWindow = () => {
  windowsList.value.push(createDefaultWindow());
  activeIndex.value = windowsList.value.length - 1;
};

const deleteWindow = (index) => {
  if (windowsList.value.length > 1) {
    windowsList.value.splice(index, 1);
    if (activeIndex.value >= windowsList.value.length) {
      activeIndex.value = windowsList.value.length - 1;
    } 
    } else {
        alert ("Должно остаться хотя бы одно окно!")
  }
};

const totalVolumes = computed(() => {
    const reportWinsSum = windowsList.value.reduce((sumAreas, window) => {
      const report = getFullWindowReport(window);
    return {
            totalWindowsillArea:   sumAreas.totalWindowsillArea   + report.windowsillArea,
            totalWindowArea:       sumAreas.totalWindowArea       + report.windowArea,
            totalWindowSlopeArea:  sumAreas.totalWindowSlopeArea  + report.windowSlopeArea,
            totalBlockPerimeter:   sumAreas.totalBlockPerimeter   + report.blockPerimeter,
            totalAreaOfWoodeParts: sumAreas.totalAreaOfWoodeParts + report.areaOfWoodeParts,
            totalGlazingArea:      sumAreas.totalGlazingArea      + report.glazingArea
    }
  }, {
        totalWindowsillArea: 0,
        totalWindowArea: 0,
        totalWindowSlopeArea: 0,
        totalBlockPerimeter: 0,
        totalAreaOfWoodeParts: 0,
        totalGlazingArea: 0 
  });
    return roundObjectValues(reportWinsSum);
    });

</script>

<template>

   <div class="app-container">
    <header class="header">
      <button class="btn btn-primary" @click="addNewWindow">+ Добавить окно</button>
      
      <div class="window-tabs">
        <button 
          v-for="(win, index) in windowsList" 
          :key="index"
          :class="['tab-btn', { active: activeIndex === index }]"
          @click="activeIndex = index"
        >
          Окно {{ index + 1 }}
        </button>
      </div>
    </header>

    <main class="main-content" v-if="currentWindow">
      <section class="editor-section">
        <h3>Редактирование окна №{{ activeIndex + 1 }}</h3>
        
        <div class="input-group">
          <label>Подоконник (Ширина / Длина)</label>
          <div class="input-row">
            <input v-model.number="currentWindow.sillW" type="number" step="0.01" placeholder="Ширина">
            <input v-model.number="currentWindow.sillL" type="number" step="0.01" placeholder="Длина">
          </div>
        </div>

        <div class="input-group">
          <label>Проем окна (Ширина / Высота)</label>
          <div class="input-row">
            <input v-model.number="currentWindow.winW" type="number" step="0.01" placeholder="Ширина">
            <input v-model.number="currentWindow.winH" type="number" step="0.01" placeholder="Высота">
          </div>
        </div>

        <div class="input-group">
          <label>Размеры блока (Ширина / Высота)</label>
          <div class="input-row">
            <input v-model.number="currentWindow.blockW" type="number" step="0.01" placeholder="Ширина">
            <input v-model.number="currentWindow.blockH" type="number" step="0.01" placeholder="Высота">
          </div>
        </div>

        <div class="input-group">
          <label>Ширина откоса и Формула дерева</label>
          <div class="input-row">
            <input v-model.number="currentWindow.slopeW" type="number" step="0.01" placeholder="Откос">
            <input v-model="currentWindow.woodFormula" type="text" placeholder="Формула (0.5*1.2)">
          </div>
        </div>

        <button class="btn btn-danger" @click="deleteWindow(activeIndex)">Удалить текущее окно</button>
      </section>

      <section class="preview-section">
        <h3>Расчет окна №{{ activeIndex + 1 }}</h3>
        <div class="results-card">
          <div class="result-item"><span>S подоконника:</span> <b>{{ activeWindowReport.windowsillArea }} м²</b></div>
          <div class="result-item"><span>S проема:</span> <b>{{ activeWindowReport.windowArea }} м²</b></div>
          <div class="result-item"><span>S откоса:</span> <b>{{ activeWindowReport.windowSlopeArea }} м²</b></div>
          <div class="result-item"><span>Периметр:</span> <b>{{ activeWindowReport.blockPerimeter }} м</b></div>
          <div class="result-item"><span>S остекления:</span> <b>{{ activeWindowReport.glazingArea }} м²</b></div>
        </div>
      </section>
    </main>

    <footer class="total-footer">
      <h2>ОБЩИЙ ИТОГ ({{ windowsList.length }} ок.)</h2>
      <div class="total-grid">
        <div class="total-box">S подоконников: <b>{{ totalVolumes.totalWindowsillArea }}</b> м²</div>
        <div class="total-box">S проёмов: <b>{{ totalVolumes.totalWindowArea }}</b> м²</div>
        <div class="total-box">S откосов: <b>{{ totalVolumes.totalWindowSlopeArea }}</b> м²</div>
        <div class="total-box">Периметры: <b>{{ totalVolumes.totalBlockPerimeter }}</b> м</div>
        <div class="total-box">S стекла: <b>{{ totalVolumes.totalGlazingArea }}</b> м²</div>
      </div>
    </footer>
  </div>

</template>

<style>

  .app-container {
    max-width: 1000px;
    margin: 0 auto;
    padding: 20px;
    font-family: 'Inter', sans-serif;
    color: #333;
  }

  .header {
    display: flex;
    flex-direction: column;
    gap: 15px;
    margin-bottom: 30px;
  }

  .window-tabs {
    display: flex;
    gap: 8px;
    overflow-x: auto;
    padding-bottom: 10px;
  }

  .tab-btn {
    padding: 8px 16px;
    border: 1px solid #ddd;
    background: #f5f5f5;
    cursor: pointer;
    border-radius: 4px;
    white-space: nowrap;
  }

  .tab-btn.active {
    background: #4a90e2;
    color: white;
    border-color: #357abd;
  }

  .main-content {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 30px;
    background: #fff;
    padding: 20px;
    border: 1px solid #eee;
    border-radius: 12px;
    box-shadow: 0 4px 6px rgba(0,0,0,0.05);
  }

  .input-group {
    margin-bottom: 15px;
  }

  .input-group label {
    display: block;
    font-size: 0.9rem;
    margin-bottom: 5px;
    font-weight: 600;
  }

  .input-row {
    display: flex;
    gap: 10px;
  }

  input {
    width: 100%;
    padding: 10px;
    border: 1px solid #ccc;
    border-radius: 6px;
    font-size: 1rem;
  }

  .results-card {
    background: #f8fafc;
    padding: 20px;
    border-radius: 10px;
    border: 1px solid #e2e8f0;
  }

  .result-item {
    display: flex;
    justify-content: space-between;
    padding: 8px 0;
    border-bottom: 1px solid #edf2f7;
  }

  .total-footer {
    margin-top: 40px;
    padding: 25px;
    background: #2d3748;
    color: white;
    border-radius: 12px;
  }

  .total-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 15px;
    margin-top: 15px;
  }

  .total-box {
    background: rgba(255,255,255,0.1);
    padding: 15px;
    border-radius: 8px;
    text-align: center;
  }

  .btn {
    padding: 10px 20px;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    font-weight: 600;
  }

  .btn-primary { background: #4a90e2; color: white; }
  .btn-danger { background: #fc8181; color: white; margin-top: 20px; }

</style>

