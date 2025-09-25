<div class="banban">
    <div class="board todo">
        <div class="item">Item</div>
        <div class="item">Item</div>
        <div class="item">Item</div>
        <div class="item">Item</div>
        <div class="item">Item</div>
        <div class="item">Item</div>
        <div class="item">Item</div>
    </div>
    <div class="board doing">
        <div class="candle">Item</div>
        <div class="item">Item</div>
        <div class="item">Item</div>
    </div>
    <div class="board done"> 
        <div class="item">Item</div>
        <div class="item">Item</div>
    </div>
</div>

<style>
    .item {
        width: 10vw;
        height: 10vw;
        background-color: darkorange;
        border-radius: 5vw;
        text-align: center;
        color: white;
        display: flex;
        justify-content: center;
        align-items: flex-end;
        padding-bottom: 16px;
        margin: 14px;
        box-shadow: 0px -12px 12px orangered;
        text-shadow: 0px 0px 8px white;
        border: 24px double orangered;
        z-index: 1;
        
    }
    .board {
        display: flex;
        justify-content: center;
        align-items: flex-start;
        flex-wrap: wrap;
        height: 94vh;
        width: 11vw;
        box-shadow: 0px -6px 144px #ff4500;
        border-radius: 6vw;
        margin: 6px;
        margin-top: 3vh;
        overflow: scroll;
        font-weight: bold;
        z-index: 2;

    }

    .todo {
        background-color: maroon;
    }

    .candle {
        width: 11vw;
        height: 73vh;
        background-color: darkorange;
        position: absolute;
        z-index: 0;
        border-radius: 6vw;
        box-shadow: 0px 6px 6px maroon;
        bottom: 2vh;
    }

    .done {
        background-color: orangered;
    }

    .banban {
        display: flex;
        justify-content: center;
        height: 100vh;
        width: 38.2vw;
        background-color: black;
    }
</style>