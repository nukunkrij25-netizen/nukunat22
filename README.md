# nukunat22
คำนวน
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Yield ห้องผสม</title>

<style>

body{
    font-family: Arial, sans-serif;
    background:#f0f0f0;
    padding:20px;
}

.container{
    max-width:700px;
    margin:auto;
}

table{
    width:100%;
    border-collapse:collapse;
    background:white;
}

td,th{
    border:1px solid #999;
    padding:10px;
    text-align:center;
}

.title{
    background:#ff00ff;
    color:white;
    font-size:22px;
    font-weight:bold;
}

.yellow{
    background:yellow;
    font-weight:bold;
}

.blue{
    background:#d9edf7;
}

.green{
    background:#00ff66;
    font-weight:bold;
}

input{
    width:100%;
    border:none;
    background:transparent;
    text-align:center;
    font-size:18px;
    outline:none;
}

.timeInput{
    background:#d9edf7;
}

button{
    margin-top:20px;
    width:100%;
    padding:15px;
    font-size:20px;
    border:none;
    border-radius:10px;
    background:#00c853;
    color:white;
}

</style>
</head>
<body>

<div class="container">

<table>

<tr>
<td colspan="3" class="title">
Yield ห้องผสม
</td>
</tr>

<tr>
<td>น้ำหนักถัง IBC</td>

<td class="blue">
<input type="number" id="ibc">
</td>

<td>KG</td>
</tr>

<tr>
<td>น้ำหนัก IBC + ยา</td>

<td class="blue">
<input type="number" id="ibcDrug">
</td>

<td>KG</td>
</tr>

<tr>
<td>น้ำหนักที่ผสมได้</td>

<td class="green" id="mixWeight">
0
</td>

<td>KG</td>
</tr>

<tr>
<td>Total Weight</td>

<td class="green" id="totalWeight">
0
</td>

<td>KG</td>
</tr>

<tr>
<td>Yield</td>

<td class="green" id="yield">
0 %
</td>

<td>%</td>
</tr>

<tr>
<td colspan="3" class="yellow">
Capsule Filling 1
</td>
</tr>

<tr>
<td>น้ำหนักภาชนะเปล่า</td>

<td class="blue">
<input type="number" id="emptyCapsule">
</td>

<td>KG</td>
</tr>

<tr>
<td>น้ำหนัก+ยา</td>

<td class="blue">
<input type="number" id="capsuleDrug">
</td>

<td>KG</td>
</tr>

<tr>
<td>น้ำหนักยา</td>

<td class="green" id="drugWeight">
0
</td>

<td>KG</td>
</tr>

</table>

<br>

<table>

<tr>
<th>เวลาเริ่ม</th>
<th>เวลาจบ</th>
<th>รวม</th>
</tr>

<tr>
<td class="blue">
<input type="time" id="start1" class="timeInput">
</td>

<td class="blue">
<input type="time" id="end1" class="timeInput">
</td>

<td class="green" id="total1">
0.00
</td>
</tr>

<tr>
<td class="blue">
<input type="time" id="start2" class="timeInput">
</td>

<td class="blue">
<input type="time" id="end2" class="timeInput">
</td>

<td class="green" id="total2">
0.00
</td>
</tr>

<tr>
<td colspan="2">
<b>Total SFO Time</b>
</td>

<td class="green" id="grandTotal">
0.00
</td>
</tr>

</table>

<button onclick="calculateAll()">
คำนวณทั้งหมด
</button>

</div>

<script>

function calculateAll(){

    // Yield

    let ibc =
    parseFloat(document.getElementById("ibc").value) || 0;

    let ibcDrug =
    parseFloat(document.getElementById("ibcDrug").value) || 0;

    let mixWeight = ibcDrug - ibc;

    let yieldPercent = 0;

    if(ibcDrug > 0){
        yieldPercent =
        (mixWeight / ibcDrug) * 100;
    }

    document.getElementById("mixWeight").innerHTML =
    mixWeight.toFixed(2);

    document.getElementById("totalWeight").innerHTML =
    ibcDrug.toFixed(2);

    document.getElementById("yield").innerHTML =
    yieldPercent.toFixed(2) + " %";


    // Capsule

    let empty =
    parseFloat(document.getElementById("emptyCapsule").value) || 0;

    let full =
    parseFloat(document.getElementById("capsuleDrug").value) || 0;

    let drug = full - empty;

    document.getElementById("drugWeight").innerHTML =
    drug.toFixed(2);


    // Time

    let total1 =
    calculateHours("start1","end1");

    let total2 =
    calculateHours("start2","end2");

    document.getElementById("total1").innerHTML =
    total1.toFixed(2);

    document.getElementById("total2").innerHTML =
    total2.toFixed(2);

    let grand = total1 + total2;

    document.getElementById("grandTotal").innerHTML =
    grand.toFixed(2);

}

function calculateHours(startId,endId){

    let start =
    document.getElementById(startId).value;

    let end =
    document.getElementById(endId).value;

    if(!start || !end){
        return 0;
    }

    let s = start.split(":");
    let e = end.split(":");

    let startTime =
    new Date(0,0,0,s[0],s[1]);

    let endTime =
    new Date(0,0,0,e[0],e[1]);

    let diff =
    (endTime - startTime) / 1000 / 60 / 60;

    return diff > 0 ? diff : 0;

}

</script>

</body>
</html>
