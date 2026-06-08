<!DOCTYPE html>
<html>
<head>
<title> Desi Candy Crush</title>
<style>
  body{
    text-align:center;
    font-family:Arial;
  }
  #board{
    width:320px;
    height:320px;
    margin:auto;
    display:grid;
    grid-template-columns:repeat(8,40px);
    gap:2px;
  }
  .candy{
    width:40px;
    height:40px;
    border-radius:5px;
    cursor:pointer;
  }
</style>
</head>
<body>

<h2>Mini Candy Crush</h2>
<div id="board"></div>

<script>
const colors = ["red","blue","green","yellow","purple","orange"];
const board = document.getElementById("board");

for(let i=0;i<64;i++){
    let candy = document.createElement("div");
    candy.classList.add("candy");
    candy.style.background =
      colors[Math.floor(Math.random()*colors.length)];
    board.appendChild(candy);
}
</script>

</body>
</html>
