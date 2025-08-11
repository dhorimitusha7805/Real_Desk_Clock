# Real_Desk_Clock
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Real Desk Clock</title>
<style>
  body {
    background-color: #121212;
    color: white;
    font-family: Arial, sans-serif;
    display: flex;
    height: 100vh;
    justify-content: center;
    align-items: center;
    margin: 0;
  }
  .clock-container {
    background: #1e1e1e;
    padding: 20px 40px;
    border-radius: 10px;
    display: flex;
    align-items: center;
    gap: 30px;
    box-shadow: 0 0 15px #b38c35;
  }
  .clock {
    position: relative;
    width: 150px;
    height: 150px;
    border: 5px solid gold;
    border-radius: 50%;
    background: white;
  }
  .clock .center {
    position: absolute;
    top: 50%;
    left: 50%;
    width: 8px;
    height: 8px;
    background: red;
    border-radius: 50%;
    transform: translate(-50%, -50%);
    z-index: 10;
  }
  .hand {
    position: absolute;
    background: black;
    top: 50%;
    left: 50%;
    transform-origin: bottom center;
    transform: translate(-50%, -100%);
  }
  .hour {
    width: 8px;
    height: 40px;
    border-radius: 6px;
  }
  .minute {
    width: 6px;
    height: 60px;
    border-radius: 6px;
  }
  .second {
    width: 2px;
    height: 70px;
    background: red;
    border-radius: 2px;
  }
  .numbers {
    position: absolute;
    width: 100%;
    height: 100%;
    pointer-events: none;
  }
  .numbers div {
    position: absolute;
    font-size: 14px;
    font-weight: bold;
    color: black;
    user-select: none;
  }
  /* Position numbers around the clock */
  .num1 { top: 15px; left: 110px; }
  .num2 { top: 40px; left: 130px; }
  .num3 { top: 70px; left: 140px; }
  .num4 { top: 100px; left: 130px; }
  .num5 { top: 125px; left: 110px; }
  .num6 { top: 140px; left: 70px; }
  .num7 { top: 125px; left: 30px; }
  .num8 { top: 100px; left: 10px; }
  .num9 { top: 70px; left: 5px; }
  .num10 { top: 40px; left: 10px; }
  .num11 { top: 15px; left: 30px; }
  .num12 { top: 5px; left: 70px; }
  
  .date-container {
    display: flex;
    gap: 15px;
  }
  .date-box {
    background: #f5f5f5;
    color: black;
    padding: 10px 15px;
    border-radius: 5px;
    min-width: 50px;
    text-align: center;
    font-weight: bold;
  }
</style>
</head>
<body>
  <div class="clock-container">
    <div class="clock" id="clock">
      <div class="center"></div>
      <div class="hand hour" id="hourHand"></div>
      <div class="hand minute" id="minuteHand"></div>
      <div class="hand second" id="secondHand"></div>
      <div class="numbers">
        <div class="num1">I</div>
        <div class="num2">II</div>
        <div class="num3">III</div>
        <div class="num4">IV</div>
        <div class="num5">V</div>
        <div class="num6">VI</div>
        <div class="num7">VII</div>
        <div class="num8">VIII</div>
        <div class="num9">IX</div>
        <div class="num10">X</div>
        <div class="num11">XI</div>
        <div class="num12">XII</div>
      </div>
    </div>
    <div class="date-container">
      <div class="date-box" id="dateDay"></div>
      <div class="date-box" id="dateDate"></div>
      <div class="date-box" id="dateMonth"></div>
    </div>
  </div>

<script>
  function updateClock() {
    const now = new Date();

    const second = now.getSeconds();
    const minute = now.getMinutes();
    const hour = now.getHours();

    // Calculate degrees
    const secondDeg = second * 6; // 360/60
    const minuteDeg = minute * 6 + second * 0.1; // 360/60 + progress of second
    const hourDeg = (hour % 12) * 30 + minute * 0.5; // 360/12 + progress of minute

    document.getElementById('secondHand').style.transform = `translate(-50%, -100%) rotate(${secondDeg}deg)`;
    document.getElementById('minuteHand').style.transform = `translate(-50%, -100%) rotate(${minuteDeg}deg)`;
    document.getElementById('hourHand').style.transform = `translate(-50%, -100%) rotate(${hourDeg}deg)`;

    // Update date info
    const days = ['SUN', 'MON', 'TUE', 'WED', 'THU', 'FRI', 'SAT'];
    const months = ['1', '2', '3', '4', '5', '6', '7', '8', '9', '10', '11', '12'];

    document.getElementById('dateDay').textContent = days[now.getDay()];
    document.getElementById('dateDate').textContent = now.getDate();
    document.getElementById('dateMonth').textContent = months[now.getMonth()];
  }

  setInterval(updateClock, 1000);
  updateClock();
</script>
</body>
</html>
