<template>
  <div id="app-root">
    <LoginView v-if="!isLoggedIn" @login-success="handleLogin" />
    
    <div v-else class="main-layout">
      <Sidebar 
        :isAdmin="isAdmin" 
        :currentView="currentView"
        @change-view="currentView = $event" 
        @logout="logout" 
      />
      <main class="content-area">
        <CalendarView :user="user" v-if="currentView === 'calendar'" />
        
        <template v-if="isAdmin">
          <TasksView v-if="currentView === 'tasks'" />
          <MembersView v-if="currentView === 'members'" />
        </template>
      </main>
    </div>
  </div>
</template>

<script>
import MembersView from './components/MembersView.vue'
import Sidebar from './components/Sidebar.vue'
import LoginView from './components/LoginView.vue'
import TasksView from './components/TasksView.vue'
import CalendarView from './components/CalendarView.vue'

export default {
  components: { Sidebar, LoginView, TasksView, CalendarView, MembersView },
  data() {
    return {
      isLoggedIn: false,
      user: null,
      currentView: 'calendar'
    }
  },
  computed: {
    // Vérification dynamique du rôle
    isAdmin() {
      // On vérifie si le rôle est 'admin' OU si c'est l'email historique
      return this.user && (this.user.role === 'admin' || this.user.email === 'admin@kleos.tn');
    }
  },
  methods: {
    handleLogin(userData) {
      this.user = userData;
      this.isLoggedIn = true;
      // Optionnel: Persistance locale pour éviter de se reconnecter au refresh
      localStorage.setItem('kleos_user', JSON.stringify(userData));
    },
    logout() {
      this.isLoggedIn = false;
      this.user = null;
      this.currentView = 'calendar';
      localStorage.removeItem('kleos_user');
    },
    checkPersistedLogin() {
      const storedUser = localStorage.getItem('kleos_user');
      if (storedUser) {
        this.user = JSON.parse(storedUser);
        this.isLoggedIn = true;
      }
    }
  },
  mounted() {
    this.checkPersistedLogin();
  }
}
</script>

<style>
/* Ton CSS reste identique */
html, body, #app, #app-root { height: 100%; margin: 0; padding: 0; font-family: 'Inter', sans-serif; }
.main-layout { display: flex; height: 100vh; }
.content-area { flex: 1; background: #f5f5f5; overflow-y: auto; }
</style>