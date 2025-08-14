<!DOCTYPE html>

<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tripoli Express - Professional Delivery Service</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }


    body {
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        min-height: 100vh;
        color: #333;
    }

    .container {
        max-width: 1200px;
        margin: 0 auto;
        padding: 20px;
    }

    .header {
        background: rgba(255, 255, 255, 0.95);
        backdrop-filter: blur(10px);
        border-radius: 20px;
        padding: 30px;
        margin-bottom: 30px;
        text-align: center;
        box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
        animation: slideDown 0.8s ease-out;
    }

    @keyframes slideDown {
        from {
            opacity: 0;
            transform: translateY(-50px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    .header h1 {
        color: #667eea;
        font-size: 2.5em;
        margin-bottom: 10px;
        font-weight: 700;
    }

    .header p {
        color: #666;
        font-size: 1.2em;
        margin-bottom: 15px;
    }

    .contact-info {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        color: white;
        border-radius: 15px;
        padding: 20px;
        margin-top: 20px;
    }

    .main-content {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 30px;
        margin-bottom: 30px;
    }

    .order-form, .tracking-section {
        background: rgba(255, 255, 255, 0.95);
        backdrop-filter: blur(10px);
        border-radius: 20px;
        padding: 30px;
        box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
        animation: fadeInUp 0.8s ease-out;
    }

    @keyframes fadeInUp {
        from {
            opacity: 0;
            transform: translateY(50px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }

    .form-group {
        margin-bottom: 20px;
    }

    label {
        display: block;
        margin-bottom: 8px;
        font-weight: 600;
        color: #333;
    }

    input, select, textarea {
        width: 100%;
        padding: 12px 16px;
        border: 2px solid #e0e0e0;
        border-radius: 12px;
        font-size: 16px;
        transition: all 0.3s ease;
        background: white;
    }

    input:focus, select:focus, textarea:focus {
        outline: none;
        border-color: #667eea;
        box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
    }

    .btn {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        color: white;
        border: none;
        padding: 15px 30px;
        border-radius: 12px;
        font-size: 16px;
        font-weight: 600;
        cursor: pointer;
        transition: all 0.3s ease;
        width: 100%;
        margin-top: 10px;
    }

    .btn:hover {
        transform: translateY(-2px);
        box-shadow: 0 10px 20px rgba(102, 126, 234, 0.3);
    }

    .btn:active {
        transform: translateY(0);
    }

    .btn:disabled {
        background: #ccc;
        cursor: not-allowed;
        transform: none;
    }

    .order-summary {
        background: #f8f9ff;
        border-radius: 12px;
        padding: 20px;
        margin: 20px 0;
        border-left: 4px solid #667eea;
    }

    .tracking-result {
        background: #f0f8ff;
        border-radius: 12px;
        padding: 20px;
        margin-top: 20px;
        display: none;
    }

    .status-active {
        background: #e8f5e8;
        border-left: 4px solid #4caf50;
    }

    .orders-list {
        background: rgba(255, 255, 255, 0.95);
        backdrop-filter: blur(10px);
        border-radius: 20px;
        padding: 30px;
        box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
        animation: fadeIn 1s ease-out;
    }

    @keyframes fadeIn {
        from { opacity: 0; }
        to { opacity: 1; }
    }

    .order-card {
        background: white;
        border-radius: 12px;
        padding: 20px;
        margin: 15px 0;
        box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        border-left: 4px solid #667eea;
        transition: transform 0.3s ease;
    }

    .order-card:hover {
        transform: translateY(-3px);
    }

    .status {
        padding: 5px 12px;
        border-radius: 20px;
        font-size: 12px;
        font-weight: 600;
        text-transform: uppercase;
    }

    .status.pending { background: #fff3cd; color: #856404; }
    .status.confirmed { background: #d4edda; color: #155724; }
    .status.pickup { background: #cce5ff; color: #004085; }
    .status.delivery { background: #e2e3ff; color: #383d41; }
    .status.delivered { background: #d1ecf1; color: #0c5460; }

    .price-display {
        font-size: 1.5em;
        font-weight: bold;
        color: #667eea;
    }

    .payment-section {
        background: #f8f9fa;
        border-radius: 12px;
        padding: 20px;
        margin: 20px 0;
        border: 2px solid #e9ecef;
    }

    .payment-methods {
        display: flex;
        gap: 10px;
        margin: 15px 0;
    }

    .payment-method {
        flex: 1;
        padding: 15px;
        border: 2px solid #e0e0e0;
        border-radius: 10px;
        text-align: center;
        cursor: pointer;
        transition: all 0.3s ease;
    }

    .payment-method.selected {
        border-color: #667eea;
        background: #f0f4ff;
    }

    .whatsapp-btn {
        background: #25d366;
        color: white;
        text-decoration: none;
        display: inline-block;
        padding: 12px 20px;
        border-radius: 10px;
        margin: 10px 5px;
        font-weight: 600;
    }

    .whatsapp-btn:hover {
        background: #128c7e;
        color: white;
        text-decoration: none;
    }

    .notification {
        position: fixed;
        top: 20px;
        right: 20px;
        background: #4caf50;
        color: white;
        padding: 15px 25px;
        border-radius: 10px;
        box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        z-index: 1000;
        display: none;
        animation: slideInRight 0.3s ease;
    }

    @keyframes slideInRight {
        from {
            transform: translateX(100%);
            opacity: 0;
        }
        to {
            transform: translateX(0);
            opacity: 1;
        }
    }

    .admin-panel {
        background: rgba(255, 255, 255, 0.95);
        backdrop-filter: blur(10px);
        border-radius: 20px;
        padding: 30px;
        margin-top: 30px;
        box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
    }

    .stats-grid {
        display: grid;
        grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
        gap: 20px;
        margin-bottom: 30px;
    }

    .stat-card {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        color: white;
        padding: 20px;
        border-radius: 15px;
        text-align: center;
    }

    .stat-number {
        font-size: 2em;
        font-weight: bold;
        margin-bottom: 10px;
    }

    .floating-btn {
        position: fixed;
        bottom: 30px;
        right: 30px;
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        color: white;
        border: none;
        border-radius: 50%;
        width: 60px;
        height: 60px;
        font-size: 24px;
        cursor: pointer;
        box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
        transition: all 0.3s ease;
        z-index: 1000;
    }

    .floating-btn:hover {
        transform: scale(1.1);
    }

    @media (max-width: 768px) {
        .main-content {
            grid-template-columns: 1fr;
        }
        .header h1 {
            font-size: 2em;
        }
        .payment-methods {
            flex-direction: column;
        }
    }
</style>


</head>
<body>
    <div class="container">
        <div class="header">
            <h1>🚚 Tripoli Express Delivery</h1>
            <p>Professional Delivery Service in Tripoli, Lebanon</p>
            <p><strong>Fast • Reliable • Secure</strong></p>
            <div class="contact-info">
                <div style="display: flex; justify-content: center; gap: 30px; flex-wrap: wrap;">
                    <div>📞 <strong>+961 78 776 604</strong></div>
                    <div>📧 <strong>mhamadmawlawi15@gmail.com</strong></div>
                    <div>🕒 <strong>24/7 Service</strong></div>
                </div>
                <div style="margin-top: 15px;">
                    <a href="https://wa.me/96178776604" class="whatsapp-btn" target="_blank">
                        💬 WhatsApp Support
                    </a>
                </div>
            </div>
        </div>


    <div class="main-content">
        <div class="order-form">
            <h2>📦 Place New Order</h2>
            <form id="orderForm">
                <div class="form-group">
                    <label for="customerName">Customer Name *</label>
                    <input type="text" id="customerName" required>
                </div>

                <div class="form-group">
                    <label for="customerPhone">Phone Number *</label>
                    <input type="tel" id="customerPhone" placeholder="+961 XX XXX XXX" required>
                </div>

                <div class="form-group">
                    <label for="customerEmail">Email (Optional)</label>
                    <input type="email" id="customerEmail" placeholder="customer@email.com">
                </div>

                <div class="form-group">
                    <label for="pickupAddress">Pickup Address *</label>
                    <textarea id="pickupAddress" rows="3" placeholder="Full pickup address in Tripoli (Street, Building, Floor)" required></textarea>
                </div>

                <div class="form-group">
                    <label for="deliveryAddress">Delivery Address *</label>
                    <textarea id="deliveryAddress" rows="3" placeholder="Full delivery address (Street, Building, Floor)" required></textarea>
                </div>

                <div class="form-group">
                    <label for="itemDescription">Item Description *</label>
                    <textarea id="itemDescription" rows="3" placeholder="What are you sending? (Documents, Food, Electronics, etc.)" required></textarea>
                </div>

                <div class="form-group">
                    <label for="itemValue">Item Value (LBP)</label>
                    <input type="number" id="itemValue" placeholder="Estimated value for insurance">
                </div>

                <div class="form-group">
                    <label for="deliveryType">Delivery Type *</label>
                    <select id="deliveryType" required>
                        <option value="">Select delivery type</option>
                        <option value="standard">Standard (2-4 hours) - 15,000 LBP</option>
                        <option value="express">Express (1-2 hours) - 25,000 LBP</option>
                        <option value="urgent">Urgent (30-60 mins) - 40,000 LBP</option>
                        <option value="scheduled">Scheduled Delivery - 20,000 LBP</option>
                    </select>
                </div>

                <div class="form-group" id="scheduledTimeGroup" style="display: none;">
                    <label for="scheduledTime">Preferred Delivery Time</label>
                    <input type="datetime-local" id="scheduledTime">
                </div>

                <div class="form-group">
                    <label for="specialInstructions">Special Instructions</label>
                    <textarea id="specialInstructions" rows="2" placeholder="Any special handling or delivery instructions"></textarea>
                </div>

                <div class="order-summary" id="orderSummary" style="display: none;">
                    <h3>📋 Order Summary</h3>
                    <div id="summaryDetails"></div>
                    <div class="price-display" id="totalPrice"></div>
                </div>

                <div class="payment-section" id="paymentSection" style="display: none;">
                    <h3>💳 Payment Method</h3>
                    <div class="payment-methods">
                        <div class="payment-method" data-method="cash">
                            <strong>💵 Cash on Pickup</strong><br>
                            <small>Pay when driver arrives</small>
                        </div>
                        <div class="payment-method" data-method="delivery">
                            <strong>💰 Cash on Delivery</strong><br>
                            <small>Pay at destination</small>
                        </div>
                        <div class="payment-method" data-method="whatsapp">
                            <strong>💬 WhatsApp Pay</strong><br>
                            <small>Confirm via WhatsApp</small>
                        </div>
                    </div>
                    <input type="hidden" id="paymentMethod" name="paymentMethod" required>
                </div>

                <button type="submit" class="btn" id="submitBtn">🚀 Confirm Order</button>
            </form>
        </div>

        <div class="tracking-section">
            <h2>📍 Track Your Order</h2>
            <div class="form-group">
                <label for="trackingNumber">Tracking Number</label>
                <input type="text" id="trackingNumber" placeholder="Enter your tracking ID (e.g., TE1001)">
            </div>
            <button type="button" class="btn" onclick="trackOrder()">🔍 Track Order</button>
            
            <div class="tracking-result" id="trackingResult">
                <h3>📦 Order Status</h3>
                <div id="statusDetails"></div>
            </div>

            <div style="margin-top: 30px; text-align: center; padding: 20px; background: #f8f9fa; border-radius: 12px;">
                <h3>🎯 Quick Actions</h3>
                <div style="margin-top: 15px;">
                    <a href="https://wa.me/96178776604?text=Hello%20Tripoli%20Express,%20I%20need%20help%20with%20my%20delivery" class="whatsapp-btn" target="_blank">
                        💬 Contact Support
                    </a>
                    <a href="https://wa.me/96178776604?text=I%20want%20to%20place%20a%20new%20order" class="whatsapp-btn" target="_blank">
                        📱 Order via WhatsApp
                    </a>
                </div>
            </div>
        </div>
    </div>

    <div class="admin-panel">
        <h2>📊 Business Dashboard</h2>
        <div class="stats-grid">
            <div class="stat-card">
                <div class="stat-number" id="totalOrders">0</div>
                <div>Total Orders</div>
            </div>
            <div class="stat-card">
                <div class="stat-number" id="todayOrders">0</div>
                <div>Today's Orders</div>
            </div>
            <div class="stat-card">
                <div class="stat-number" id="activeDeliveries">0</div>
                <div>Active Deliveries</div>
            </div>
            <div class="stat-card">
                <div class="stat-number" id="totalRevenue">0</div>
                <div>Revenue (LBP)</div>
            </div>
        </div>
    </div>

    <div class="orders-list">
        <h2>📋 Live Orders Dashboard</h2>
        <div id="ordersList"></div>
    </div>
</div>

<div class="notification" id="notification"></div>
<button class="floating-btn" onclick="scrollToTop()" title="Back to top">↑</button>

<script>
    let orders = JSON.parse(localStorage.getItem('deliveryOrders')) || [];
    let orderCounter = parseInt(localStorage.getItem('orderCounter')) || 1000;
    let selectedPaymentMethod = '';

    // Initialize page
    document.addEventListener('DOMContentLoaded', function() {
        updateOrdersList();
        updateStats();
        
        document.getElementById('deliveryType').addEventListener('change', function() {
            updateOrderSummary();
            toggleScheduledTime();
        });
        
        document.getElementById('orderForm').addEventListener('input', updateOrderSummary);
        
        // Payment method selection
        document.querySelectorAll('.payment-method').forEach(method => {
            method.addEventListener('click', function() {
                document.querySelectorAll('.payment-method').forEach(m => m.classList.remove('selected'));
                this.classList.add('selected');
                selectedPaymentMethod = this.dataset.method;
                document.getElementById('paymentMethod').value = selectedPaymentMethod;
            });
        });

        // Auto-refresh every 30 seconds
        setInterval(() => {
            updateOrdersList();
            updateStats();
        }, 30000);
    });

    function toggleScheduledTime() {
        const deliveryType = document.getElementById('deliveryType').value;
        const scheduledGroup = document.getElementById('scheduledTimeGroup');
        
        if (deliveryType === 'scheduled') {
            scheduledGroup.style.display = 'block';
            document.getElementById('scheduledTime').required = true;
        } else {
            scheduledGroup.style.display = 'none';
            document.getElementById('scheduledTime').required = false;
        }
    }

    function updateOrderSummary() {
        const deliveryType = document.getElementById('deliveryType').value;
        const summaryDiv = document.getElementById('orderSummary');
        const paymentSection = document.getElementById('paymentSection');
        const summaryDetails = document.getElementById('summaryDetails');
        const totalPrice = document.getElementById('totalPrice');

        if (deliveryType) {
            let price = 0;
            let time = '';
            
            switch(deliveryType) {
                case 'standard':
                    price = 15000;
                    time = '2-4 hours';
                    break;
                case 'express':
                    price = 25000;
                    time = '1-2 hours';
                    break;
                case 'urgent':
                    price = 40000;
                    time = '30-60 minutes';
                    break;
                case 'scheduled':
                    price = 20000;
                    time = 'Scheduled time';
                    break;
            }

            const itemValue = document.getElementById('itemValue').value;
            const insuranceFee = itemValue ? Math.max(2000, itemValue * 0.01) : 0;
            const totalAmount = price + insuranceFee;

            summaryDetails.innerHTML = `
                <p><strong>🕒 Delivery Time:</strong> ${time}</p>
                <p><strong>🚚 Service:</strong> ${deliveryType.charAt(0).toUpperCase() + deliveryType.slice(1)} Delivery</p>
                <p><strong>💵 Base Price:</strong> ${price.toLocaleString()} LBP</p>
                ${insuranceFee > 0 ? `<p><strong>🛡 Insurance:</strong> ${insuranceFee.toLocaleString()} LBP</p>` : ''}
                <hr style="margin: 10px 0;">
            `;
            totalPrice.textContent = `Total: ${totalAmount.toLocaleString()} LBP`;
            summaryDiv.style.display = 'block';
            paymentSection.style.display = 'block';
        } else {
            summaryDiv.style.display = 'none';
            paymentSection.style.display = 'none';
        }
    }

    function calculatePrice(deliveryType, itemValue = 0) {
        let basePrice = 0;
        switch(deliveryType) {
            case 'standard': basePrice = 15000; break;
            case 'express': basePrice = 25000; break;
            case 'urgent': basePrice = 40000; break;
            case 'scheduled': basePrice = 20000; break;
        }
        
        const insurance = itemValue ? Math.max(2000, itemValue * 0.01) : 0;
        return basePrice + insurance;
    }

    document.getElementById('orderForm').addEventListener('submit', function(e) {
        e.preventDefault();
        
        if (!selectedPaymentMethod) {
            showNotification('Please select a payment method', 'error');
            return;
        }

        const submitBtn = document.getElementById('submitBtn');
        submitBtn.disabled = true;
        submitBtn.textContent = 'Processing...';

        const itemValue = parseFloat(document.getElementById('itemValue').value) || 0;
        const deliveryType = document.getElementById('deliveryType').value;
        const totalPrice = calculatePrice(deliveryType, itemValue);
        
        const orderData = {
            id: `TE${orderCounter++}`,
            customerName: document.getElementById('customerName').value,
            customerPhone: document.getElementById('customerPhone').value,
            customerEmail: document.getElementById('customerEmail').value || '',
            pickupAddress: document.getElementById('pickupAddress').value,
            deliveryAddress: document.getElementById('deliveryAddress').value,
            itemDescription: document.getElementById('itemDescription').value,
            itemValue: itemValue,
            deliveryType: deliveryType,
            scheduledTime: document.getElementById('scheduledTime').value || '',
            specialInstructions: document.getElementById('specialInstructions').value || '',
            paymentMethod: selectedPaymentMethod,
            totalPrice: totalPrice,
            status: 'pending',
            timestamp: new Date().toISOString(),
            estimatedDelivery: calculateEstimatedDelivery(deliveryType),
            driverAssigned: false,
            paymentStatus: 'pending'
        };

        orders.unshift(orderData);
        localStorage.setItem('deliveryOrders', JSON.stringify(orders));
        localStorage.setItem('orderCounter', orderCounter.toString());

        // Simulate real-time order processing
        setTimeout(() => {
            updateOrderStatus(orderData.id, 'confirmed');
            sendWhatsAppNotification(orderData);
        }, 2000);

        setTimeout(() => updateOrderStatus(orderData.id, 'pickup'), 5000);
        setTimeout(() => updateOrderStatus(orderData.id, 'delivery'), 15000);

        showNotification(`✅ Order Confirmed! Tracking ID: ${orderData.id}`, 'success');
        
        // Show order confirmation
        const confirmationMessage = `


🎉 ORDER CONFIRMED!
📋 Tracking ID: ${orderData.id}
💰 Total: ${totalPrice.toLocaleString()} LBP
📞 Support: +961 78 776 604
⏰ Estimated Delivery: ${orderData.estimatedDelivery}

📱 You will receive WhatsApp updates on your order status.
`;


        alert(confirmationMessage);
        
        document.getElementById('orderForm').reset();
        document.getElementById('orderSummary').style.display = 'none';
        document.getElementById('paymentSection').style.display = 'none';
        selectedPaymentMethod = '';
        document.querySelectorAll('.payment-method').forEach(m => m.classList.remove('selected'));
        
        submitBtn.disabled = false;
        submitBtn.textContent = '🚀 Confirm Order';
        
        updateOrdersList();
        updateStats();
    });

    function sendWhatsAppNotification(order) {
        // Create WhatsApp message for business owner
        const message = `🚚 NEW ORDER ALERT!


Order ID: ${order.id}
Customer: ${order.customerName}
Phone: ${order.customerPhone}
From: ${order.pickupAddress}
To: ${order.deliveryAddress}
Item: ${order.itemDescription}
Type: ${order.deliveryType}
Payment: ${order.paymentMethod}
Total: ${order.totalPrice.toLocaleString()} LBP
Time: ${new Date().toLocaleString()}`;


        // Auto-open WhatsApp with the order details (for business owner)
        const whatsappUrl = `https://wa.me/96178776604?text=${encodeURIComponent(message)}`;
        
        // Create a notification link
        showNotification(`📱 Order sent to WhatsApp! Click to view`, 'info', () => {
            window.open(whatsappUrl, '_blank');
        });
    }

    function calculateEstimatedDelivery(type) {
        const now = new Date();
        let minutes = 0;
        
        switch(type) {
            case 'standard': minutes = 180; break;
            case 'express': minutes = 90; break;
            case 'urgent': minutes = 45; break;
            case 'scheduled': 
                const scheduledTime = document.getElementById('scheduledTime').value;
                return scheduledTime ? new Date(scheduledTime).toLocaleString() : 'Scheduled';
        }
        
        now.setMinutes(now.getMinutes() + minutes);
        return now.toLocaleString('en-US', {
            weekday: 'short',
            month: 'short',
            day: 'numeric',
            hour: '2-digit',
            minute: '2-digit'
        });
    }

    function updateOrderStatus(orderId, newStatus) {
        const orderIndex = orders.findIndex(order => order.id === orderId);
        if (orderIndex !== -1) {
            orders[orderIndex].status = newStatus;
            
            // Simulate driver assignment
            if (newStatus === 'pickup' && !orders[orderIndex].driverAssigned) {
                orders[orderIndex].driverAssigned = true;
                orders[orderIndex].driverName = 'Ahmed Mohammad';
                orders[orderIndex].driverPhone = '+961 78 776 604';
            }
            
            localStorage.setItem('deliveryOrders', JSON.stringify(orders));
            updateOrdersList();
            updateStats();
            
            // Show status update notification
            const statusMessages = {
                'confirmed': '✅ Order confirmed and being processed',
                'pickup': '🚚 Driver assigned and heading to pickup',
                'delivery': '🏃‍♂ Package picked up, now delivering',
                'delivered': '✨ Package delivered successfully'
            };
            
            if (statusMessages[newStatus]) {
                showNotification(`Order ${orderId}: ${statusMessages[newStatus]}`, 'info');
            }
        }
    }

    function trackOrder() {
        const trackingNumber = document.getElementById('trackingNumber').value.trim().toUpperCase();
        const result = document.getElementById('trackingResult');
        const statusDetails = document.getElementById('statusDetails');

        if (!trackingNumber) {
            showNotification('Please enter a tracking number', 'error');
            return;
        }

        const order = orders.find(o => o.id.toUpperCase() === trackingNumber);
        
        if (order) {
            const statusMap = {
                'pending': '📋 Order Received - Processing your request',
                'confirmed': '✅ Order Confirmed - Driver being assigned',
                'pickup': '🚚 Driver En Route - Picking up your item',
                'delivery': '🏃‍♂ Out for Delivery - On the way to destination',
                'delivered': '✨ Delivered Successfully'
            };

            const progressPercentage = {
                'pending': 20,
                'confirmed': 40,
                'pickup': 60,
                'delivery': 80,
                'delivered': 100
            };

            statusDetails.innerHTML = `
                <div class="order-card ${order.status}">
                    <h4>📦 Order #${order.id}</h4>
                    <div style="background: #
