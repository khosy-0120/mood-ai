# mood-aiconst URL = "https://teachablemachine.withgoogle.com/models/F2yNdYt2g/"; // 你的模型链接

let model, webcam, labelContainer, maxPredictions;

async function init() {
  const modelURL = URL + "model.json";
  const metadataURL = URL + "metadata.json";

  model = await tmImage.load(modelURL, metadataURL);
  maxPredictions = model.getTotalClasses();

  webcam = new tmImage.Webcam(224, 224, true);
  await webcam.setup();
  await webcam.play();
  window.requestAnimationFrame(loop);

  document.getElementById("webcam-container").appendChild(webcam.canvas);

  labelContainer = document.getElementById("label-container");
  for (let i = 0; i < maxPredictions; i++) {
    labelContainer.appendChild(document.createElement("div"));
  }
}

async function loop() {
  webcam.update();
  await predict();
  window.requestAnimationFrame(loop);
}

async function predict() {
  const prediction = await model.predict(webcam.canvas);
  prediction.sort((a, b) => b.probability - a.probability);
  const top = prediction[0];
  labelContainer.innerHTML = `
      <strong>Result：</strong> ${top.className}<br>
      <strong>you are：</strong> ${getAdvice(top.className)}
  `;
}

function getAdvice(label) {
  if (label === "Class 1") return "High Five";
  if (label === "Class 2") return "Well done";
  if (label === "Angry") return "深呼吸一口，放松心情.";
  if (label === "Neutral") return "看起来很平静～不错哦！";
  return "我还在学习中...";
}

init();

body {
  font-family: Arial, sans-serif;
  text-align: center;
  background-color: #f0f0f0;
  padding-top: 50px;
}

h1 {
  color: #333;
}

#label-container {
  margin-top: 25px;
  font-size: 20px;
}

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>MoodAI – AI 情绪识别助手</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <h1>MoodAI – AI 情绪识别助手</h1>

  <div id="webcam-container"></div>
  <div id="label-container"></div>

  <!-- 引入 TensorFlow.js（必须） -->
  <script src="https://cdn.jsdelivr.net/npm/@tensorflow/tfjs@3.9.0/dist/tf.min.js"></script>

  <!-- 引入 Teachable Machine 图像库 -->
  <script src="https://cdn.jsdelivr.net/npm/@teachablemachine/image@0.8/dist/teachablemachine-image.min.js"></script>

  <!-- 主 JS 文件 -->
  <script src="script.js"></script>
</body>
</html>
