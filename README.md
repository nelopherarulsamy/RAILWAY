# RAILWAY
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Railway Part Details</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
      background: url('https://cdn.pixabay.com/photo/2023/04/10/15/20/railway-7914047_1280.jpg') no-repeat center center/cover;
      height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .card {
      background: rgba(255, 255, 255, 0.85);
      backdrop-filter: blur(8px);
      padding: 30px 40px;
      border-radius: 15px;
      box-shadow: 0 8px 25px rgba(0,0,0,0.3);
      max-width: 600px;
      width: 90%;
      text-align: left;
      animation: fadeIn 1s ease-in-out;
    }
    h1 {
      color: #2c3e50;
      text-align: center;
      font-size: 28px;
      margin-bottom: 20px;
      border-bottom: 2px solid #ccc;
      padding-bottom: 10px;
    }
    p {
      font-size: 17px;
      margin: 12px 0;
      color: #333;
      padding: 10px;
      border-left: 4px solid #0078D7;
      background: #f9f9f9;
      border-radius: 6px;
      transition: all 0.3s ease;
    }
    p:hover {
      background: #eef6ff;
      transform: translateX(5px);
    }
    @keyframes fadeIn {
      from {opacity: 0; transform: translateY(20px);}
      to {opacity: 1; transform: translateY(0);}
    }
  </style>
</head>
<body>
  <div class="card" id="partDetails">
    <h1>Railway Part Details</h1>
    <p id="uid">UID: ERC-LOT12345-0001</p>
    <p id="partType">Part Type: Elastic Rail Clip</p>
    <p id="manufacturer">Manufacturer: ABC Steel Works</p>
    <p id="lotNumber">Lot Number: LOT12345</p>
    <p id="manufactureDate">Manufacturing Date: 2025-01-12</p>
    <p id="warranty">Warranty: 5 Years</p>
    <p id="expiryDate">Expiry Date: 2030-01-12</p>
  </div>

  <script>
    // Get query parameters from URL
    const params = new URLSearchParams(window.location.search);

    const uid = params.get('uid') || 'ERC-LOT12345-0001';
    const partType = params.get('type') || 'Elastic Rail Clip';
    const manufacturer = params.get('manufacturer') || 'ABC Steel Works';
    const lotNumber = params.get('lot') || 'LOT12345';
    const manufactureDate = params.get('date') || '2025-01-12';
    const warranty = params.get('warranty') || '5 Years';
    const expiryDate = params.get('expiry') || '2030-01-12';

    // Set the values in the HTML
    document.getElementById('uid').innerText = `UID: ${uid}`;
    document.getElementById('partType').innerText = `Part Type: ${partType}`;
    document.getElementById('manufacturer').innerText = `Manufacturer: ${manufacturer}`;
    document.getElementById('lotNumber').innerText = `Lot Number: ${lotNumber}`;
    document.getElementById('manufactureDate').innerText = `Manufacturing Date: ${manufactureDate}`;
    document.getElementById('warranty').innerText = `Warranty: ${warranty}`;
    document.getElementById('expiryDate').innerText = `Expiry Date: ${expiryDate}`;
  </script>
</body>
</html>
