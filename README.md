
<div id="background" style="height: 200px;"></div>
<button id="btn">Change  Will</button>

<script>
    var i = 0;
    
    document.getElementById("btn").onclick = function change() {
      var doc = document.getElementById("background");
      var color = ["black", "blue", "brown", "green", "yellow"];
      doc.style.backgroundColor = color[i];
    
      i = (i + 1) % color.length;
    }

</script>