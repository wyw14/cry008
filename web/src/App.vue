<script setup lang="ts">const modules = ["班级数据范围", "每日申报", "晨检复核", "异常预警和审计导出"]</script>
<template><main><h1>幼儿园健康打卡与体温预警平台</h1><ul><li v-for="item in modules" :key="item">{{ item }}</li></ul></main></template>
<style>body{font-family:system-ui;background:#f5f7fb}main{max-width:900px;margin:3rem auto;background:white;padding:2rem;border-radius:16px}</style>
