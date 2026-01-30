<!DOCTYPE html>
<html>
<body>
  <button onclick="predictColor()">Predict</button>
  <p id="result"></p>
  <script>
    function predictColor() {
      const colors = ['Red', 'Green', 'Violet'];
      const randomColor = colors[Math.floor(Math.random() * 3)];
      document.getElementById('result').innerText = 'Predicted: ' + randomColor;
    }
  </script>
</body>
</html>












