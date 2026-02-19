<template>
  <div class="cal-wrapper">
    <header>
      <h1>{{ moisNoms[currentDate.getMonth()] }} <span>{{ currentDate.getFullYear() }}</span></h1>
      <div class="btns">
        <button @click="changeMonth(-1)">❮</button>
        <button @click="currentDate = new Date(); load()" class="today">Aujourd'hui</button>
        <button @click="changeMonth(1)">❯</button>
      </div>
    </header>

    <div class="calendar-grid">
      <div v-for="h in ['Lun','Mar','Mer','Jeu','Ven','Sam','Dim']" :key="h" class="day-h">{{h}}</div>
      
      <div v-for="(j, i) in jours" :key="i" class="cell" :class="{ 'off': !j.num, 'today': isToday(j.num) }">
        <span class="day-n">{{ j.num }}</span>
        <div class="tasks">
          <div v-for="p in j.items" :key="p._id" :class="['task', p.statut]" @click="toggleStatus(p)">
            <span class="t-text">{{ p.titre }}</span>
            <span class="t-check">{{ p.statut === 'termine' ? '✓' : '' }}</span>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
const URL = 'http://localhost:5000/api/tasks'

export default {
  props: ['user'],
  data() {
    return {
      currentDate: new Date(),
      projets: [], 
      jours: [],
      moisNoms: ["Janvier", "Février", "Mars", "Avril", "Mai", "Juin", "Juillet", "Août", "Septembre", "Octobre", "Novembre", "Décembre"]
    }
  },
  methods: {
    async load() {
      try {
        const res = await fetch(URL);
        this.projets = await res.json();
        this.build();
      } catch (err) {
        console.error("Erreur chargement calendrier:", err);
      }
    },
    async toggleStatus(p) {
      // Sécurité : ID MongoDB de l'utilisateur vs ID du propriétaire de la tâche
      const ownerId = p.memberId._id || p.memberId;
      if (this.user.email !== 'admin@kleos.tn' && ownerId !== this.user._id) return;

      try {
        await fetch(`${URL}/${p._id}`, {
          method: 'PATCH',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ statut: p.statut === 'en-cours' ? 'termine' : 'en-cours' })
        });
        this.load();
      } catch (err) {
        console.error("Erreur update statut:", err);
      }
    },
    changeMonth(d) { 
      this.currentDate = new Date(this.currentDate.setMonth(this.currentDate.getMonth() + d)); 
      this.load(); 
    },
    isToday(d) { 
      let t = new Date(); 
      return d === t.getDate() && 
             this.currentDate.getMonth() === t.getMonth() && 
             this.currentDate.getFullYear() === t.getFullYear(); 
    },
    build() {
      const y = this.currentDate.getFullYear();
      const m = this.currentDate.getMonth();
      const start = (new Date(y, m, 1).getDay() + 6) % 7;
      const days = new Date(y, m + 1, 0).getDate();
      
      this.jours = Array(start).fill({}).concat(Array.from({length: days}, (_, i) => {
        const jourNum = i + 1;
        
        // FORMAT DYNAMIQUE POUR MATCH MONGODB (MM/DD/YYYY)
        const mois = String(m + 1).padStart(2, '0');
        const jour = String(jourNum).padStart(2, '0');
        const dStr = `${mois}/${jour}/${y}`; 

        return {
          num: jourNum,
          items: this.projets.filter(p => {
            // On nettoie les strings pour éviter les espaces invisibles
            const dateTask = p.date ? p.date.trim() : '';
            const deadlineTask = p.deadline ? p.deadline.trim() : '';
            return dateTask === dStr || deadlineTask === dStr;
          })
        };
      }));
    }
  },
  mounted() { this.load(); }
}
</script>

<style scoped>
.cal-wrapper { padding: 30px; height: 100vh; display: flex; flex-direction: column; gap: 20px; background: #f4f6f8; }
header { display: flex; justify-content: space-between; align-items: center; }
h1 { font-size: 1.6rem; color: #1e293b; margin: 0; }
h1 span { color: #00d4ff; font-weight: 300; }
.btns { display: flex; gap: 8px; }
button { padding: 8px 15px; border: 1px solid #e2e8f0; background: white; border-radius: 8px; cursor: pointer; transition: 0.2s; font-weight: 500; }
button:hover { background: #edf2f7; }
button.today { background: #1e293b; color: white; border: none; }
.calendar-grid { display: grid; grid-template-columns: repeat(7, 1fr); grid-auto-rows: 1fr; flex-grow: 1; background: #e2e8f0; gap: 1px; border-radius: 12px; overflow: hidden; border: 1px solid #e2e8f0; box-shadow: 0 4px 12px rgba(0,0,0,0.03); }
.day-h { background: #f8fafc; padding: 12px; text-align: center; font-size: 11px; font-weight: 700; color: #94a3b8; text-transform: uppercase; }
.cell { background: white; padding: 10px; display: flex; flex-direction: column; gap: 6px; position: relative; }
.off { background: #fcfcfc; }
.today { background: #f0faff; }
.day-n { font-size: 13px; font-weight: 700; color: #64748b; }
.today .day-n { color: #00d4ff; }
.tasks { display: flex; flex-direction: column; gap: 4px; }
.task { font-size: 10px; padding: 6px 10px; border-radius: 6px; cursor: pointer; display: flex; justify-content: space-between; align-items: center; font-weight: 600; transition: transform 0.1s; }
.task:active { transform: scale(0.96); }
.en-cours { background: #00d4ff; color: white; box-shadow: 0 2px 4px rgba(0,212,255,0.2); }
.termine { background: #f1f5f9; color: #94a3b8; text-decoration: line-through; border: 1px solid #e2e8f0; }
.t-check { font-size: 11px; font-weight: bold; }
</style>