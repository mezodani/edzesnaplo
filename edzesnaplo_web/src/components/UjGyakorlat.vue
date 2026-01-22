<script>
export default {
    data() {
        return {
            ujGyakorlat: {
                gyakorlat: "",
                ismetlesszam: 0,
                datum: "2026-10-10"
            }
        }
    },
    methods: {
        rogzit() {
            this.$emit("transferData", this.ujGyakorlat);
        }
    }
}
</script>

<template>
    <div style="padding: 5%; background-color: lightgray;border-radius: 5%;">
        <form>
            <div class="mb-3">
                <label for="gyakorlat" class="form-label">Elvegzett gyakorlat</label>
                <input type="text" v-model="ujGyakorlat.gyakorlat" class="form-control" id="gyakorlat">
            </div>
            <div class="mb-3">
                <label for="sorozatszam" class="form-label">Sorozatszam</label>
                <input type="number" v-model="ujGyakorlat.ismetlesszam" class="form-control" id="sorozatszam">
            </div>
            <input style="width: 100%;" type="button" class="btn btn-primary" @click="rogzit" value="Rogzit">
        </form>
    </div>
</template>

<style scoped></style>