<script lang="ts">
    export let text: string = "Click Me";
</script>

<button>{text}</button>

<style>
    button {
        padding: 10px 20px;
        background-color: #ff3e00;
        color: white;
        border: none;
        border-radius: 5px;
        font-size: 16px;
        cursor: pointer;
    }
</style>