<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Invoice - Faishon</title>

<style>
body {
    font-family: Arial, sans-serif;
    background: #f5f5f5;
    margin: 0;
    padding: 20px;
}

.invoice {
    max-width: 400px;
    margin: auto;
    background: white;
    padding: 20px;
    border-radius: 10px;
    box-shadow: 0 5px 15px rgba(0,0,0,0.1);
}

.header {
    text-align: center;
    border-bottom: 2px dashed #ddd;
    padding-bottom: 10px;
}

.header h1 {
    margin: 0;
    color: #333;
}

.header p {
    margin: 5px 0;
    color: #777;
    font-size: 14px;
}

.info {
    margin: 15px 0;
    font-size: 14px;
}

.info div {
    margin-bottom: 5px;
}

table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 10px;
}

table th, table td {
    text-align: left;
    padding: 8px;
    border-bottom: 1px solid #eee;
    font-size: 14px;
}

table th {
    background: #fafafa;
}

.total {
    margin-top: 15px;
    font-size: 14px;
}

.total div {
    display: flex;
    justify-content: space-between;
    margin: 5px 0;
}

.total .final {
    font-weight: bold;
    font-size: 16px;
    border-top: 2px dashed #ddd;
    padding-top: 10px;
}

.footer {
    text-align: center;
    margin-top: 20px;
    font-size: 14px;
    color: #555;
}

.print-btn {
    margin-top: 15px;
    width: 100%;
    padding: 10px;
    background: #000;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}

.print-btn:hover {
    background: #333;
}
</style>

</head>

<body>

<div class="invoice">

    <div class="header">
        <h1>Faishon</h1>
        <p>Agra</p>
    </div>

    <div class="info">
        <div><strong>Bill No:</strong> INV-0001</div>
        <div><strong>Date:</strong> 23 Apr 2026, 01:08 PM</div>
        <div><strong>Customer:</strong> Ankit Kumar</div>
    </div>

    <table>
        <tr>
            <th>Item</th>
            <th>Qty</th>
            <th>Price</th>
        </tr>
        <tr>
            <td>Shirt</td>
            <td>2</td>
            <td>₹1000</td>
        </tr>
        <tr>
            <td>Pant</td>
            <td>1</td>
            <td>₹500</td>
        </tr>
        <tr>
            <td>Belt</td>
            <td>1</td>
            <td>₹200</td>
        </tr>
    </table>

    <div class="total">
        <div><span>Subtotal:</span> <span>₹1700</span></div>
        <div><span>Discount:</span> <span>-₹200</span></div>
        <div class="final"><span>Total:</span> <span>₹1500</span></div>
    </div>

    <div class="footer">
        <p>Thank you for shopping! 😊</p>
        <p>Visit again soon!</p>
    </div>

    <button class="print-btn" onclick="window.print()">Print / Save PDF</button>

</div>

</body>
</html>
