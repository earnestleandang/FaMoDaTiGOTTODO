<script>
    import BanBan from './BanBan.svelte';
    import EianMan from './EianMan.svelte';
    import CC from './CalNClock.svelte';
</script>

<div class="container">
    <BanBan></BanBan>
    <EianMan></EianMan>
    <CC></CC>
</div>

<style>
    .container {
        display: flex;
        margin-top: -1vh;
        margin-left: -1vh;
        margin-bottom: -1vh;
        margin-right: -1vh;
    }
</style>