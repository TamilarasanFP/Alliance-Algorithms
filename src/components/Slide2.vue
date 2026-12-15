<template>
  <div class="slide-wrapper">
    <div class="navbar">
      <h2 class="navbar-title">{{ topic }}</h2>
      <img class="navbar-logo" src="../assets/logo.png" />
    </div>
    <div class="slide-body">
      <div class="row-main">
        <slot name="content" /> <!-- html code here-->
      </div>
    </div>
  </div>
</template>

<script setup>
defineProps({
  topic: {
    type: String,
    required: true,
  },
  subTopic: {
    type: String,
    default: '',
  }
});
</script>

<style scoped>

.slide-wrapper {
  margin-top: -10px;
  margin-left: -30px;
  width: 107%;
  height: 100%;
  font-size: 0.8rem;
  font-weight: 400;
  font-family: 'Nunito Sans', sans-serif;
}
.slide-body {
  display: flex;
  flex-direction: column;
  border-radius: 4px;
  height: 100%;
}

.cont {
  background-color: #F05136;   /* FACE Prep red */
}

.navbar {
  display: flex;
  flex-direction: row;
  flex-wrap: nowrap;       /* title and logo never split onto two lines */
  justify-content: space-between;
  align-items: center;     /* title and logo share one centre line */
  gap: 0.75rem;
  height: 40px;
  padding: 0 10px;
  background-color: #ffffff;
  position: fixed;
  top: 17px;               /* gap above the red bar — keep equal to the gap below it */
  width: 94.7%;
  box-sizing: border-box;
}

.navbar-title {
  flex: 1;                 /* takes the space left of the logo */
  display: flex;
  align-items: center;
  height: 40px;
  margin: 0 0 0 -10px;
  padding: 0 0 0 10px;
  line-height: 1;          /* stops the theme's h2 line-height pushing text down */
  font-size: 1.5rem;
  font-weight: 800;
  background-color: #F05136;   /* FACE Prep red */
  color: #ffffff;
  border-radius: 5px;
  border: none;
}

.navbar > img {
  display: block;          /* removes the gap under inline images */
  height: 30px;
  width: auto;
  margin: 0;
  flex-shrink: 0;
  position: relative;
  top: 8px;                /* centres the logo on the red bar — adjust ±2px if needed */
}

.row-main {
  width: 100%;
  height: 90%;
  margin-top: 40px;       /* gap below the red bar — lower = heading moves up */
  overflow-x: auto;
  overflow-y: auto;
  scrollbar-width: thin;
}
</style>