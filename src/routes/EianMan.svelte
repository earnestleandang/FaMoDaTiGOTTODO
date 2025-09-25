<div class="eianman">
    <div class="matrixslot">
        <div class="important-urgent">Todo</div>
        <div class="important-urgent">Todo</div>
    </div>
    <div class="matrixslot">
        <div class="unurgent">unurgent</div>
    </div>
    <div class="matrixslot dark">
        <div class="unimportant">unimportant</div>
    </div>
    <div class="matrixslot dark">
        <div class="unimportant-unurgent">unimporrtant-unurgent</div>
    </div>
    <div class="add-button"></div>
</div>

<style>
    .important-urgent {
        background-color: aquamarine;
        box-shadow: 0px 2px 2px aquamarine;
        width: 12vw;
        height: 4vh;
        margin: 8px;
        border-radius: 2px;
        color: white;
    }
    .unurgent {
        background-color: turquoise;
        width: 12vw;
        height: 4vh;
        margin: 8px;
        border-radius: 2px;
        box-shadow: inset 2px 2px 2px rgba(0, 0, 0, 0.382);
        color: grey;
    }
    .unimportant {
        background-color: LightGreen;
        width: 12vw;
        height: 4vh;
        margin: 8px;
        border-radius: 2px;
        box-shadow: inset 2px 2px 2px rgba(0, 0, 0, 0.382);
        color: grey;
    }
    .unimportant-unurgent {
        background-color: lightgreen;
        width: 12vw;
        height: 4vh;
        margin: 8px;
        border-radius: 2px;
        box-shadow: inset 2px 2px 2px rgba(0, 0, 0, 0.382);
        color: black;
    }
    .matrixslot {
        display: flex;
        justify-content: flex-start;
        flex-direction: column;
        height: 46vh;
        width: 13vw;
        background-color: white; 
        margin: 10px;
        border-radius: 8px;
        box-shadow: inset 2px 2px 2px rgba(0, 0, 0, 0.382);
        padding-top: 8px;
    }
    .add-button {
        height: 8vh;
        width: 8vh;
        border: 12px double LightGreen;
        border-radius: 6vh;
        position: absolute;
        top: 45vh;
        box-shadow: 2px 2px 2px rgba(0, 0, 0, 0.382);
    }
    .eianman {
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        height: 98vh;
        width: 31vw;
        background-color: #90ee90;
        box-shadow: 2px 2px 2px rgba(0, 0, 0, 0.382);
        margin-left: 1vh;
        margin-right: 1vh;
        margin-top: 1vh;
        font-weight: bold;
        font-style: italic;
    }
</style>