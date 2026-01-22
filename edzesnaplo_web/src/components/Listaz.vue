<script>
    export default {
        props: {
            edzesek: Array
        }
    }
</script>

<template>
  <div style="padding: 5%; background-color: lightgray;border-radius: 5%;">
    <div class="list-group">
        <div class="list-group-item" v-for="edzes in edzesek">
            {{ edzes.created_at }}
        </div>
    </div>
  </div>
</template>

<style scoped></style>