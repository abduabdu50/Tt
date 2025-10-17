
// ==================== نظام الورشة السهل ====================
class SimpleWorkshopSystem {
    constructor() {
        this.invoices = [];
        this.payments = [];
    }

    // إضافة فاتورة جديدة
    addInvoice(type, clientName, quantity, unitPrice) {
        const total = quantity * unitPrice;
        const invoice = {
            id: Date.now(),
            type: type,
            clientName: clientName,
            quantity: quantity,
            unitPrice: unitPrice,
            total: total,
            date: new Date(),
            paid: 0,
            remaining: total
        };
        this.invoices.push(invoice);
        return invoice;
    }

    // تسجيل سداد
    addPayment(clientName, amount, notes = '') {
        const payment = {
            id: Date.now(),
            clientName: clientName,
            amount: amount,
            notes: notes,
            date: new Date()
        };
        this.payments.push(payment);
        
        // تحديث رصيد الفواتير
        this.updateInvoiceBalance(clientName, amount);
        return payment;
    }

    // تحديث رصيد الفواتير
    updateInvoiceBalance(clientName, amount) {
        let remainingAmount = amount;
        
        // البحث عن فواتير العميل غير المسددة
        const clientInvoices = this.invoices.filter(inv => 
            inv.clientName === clientName && inv.remaining > 0
        );

        for (let invoice of clientInvoices) {
            if (remainingAmount <= 0) break;
            
            const paymentAmount = Math.min(remainingAmount, invoice.remaining);
            invoice.paid += paymentAmount;
            invoice.remaining -= paymentAmount;
            remainingAmount -= paymentAmount;
        }
    }

    // حساب الإجماليات
    getTotals() {
        const totalInvoices = this.invoices.reduce((sum, inv) => sum + inv.total, 0);
        const totalPaid = this.invoices.reduce((sum, inv) => sum + inv.paid, 0);
        const totalRemaining = this.invoices.reduce((sum, inv) => sum + inv.remaining, 0);
        
        return {
            totalInvoices: totalInvoices,
            totalPaid: totalPaid,
            totalRemaining: totalRemaining
        };
    }
}

// ==================== الواجهة البسيطة ====================
const SimpleWorkshopApp = () => {
    const [system] = React.useState(() => new SimpleWorkshopSystem());
    const [currentView, setCurrentView] = React.useState('main'); // 'main', 'invoice-type', 'invoice-form', 'payment'
    const [selectedType, setSelectedType] = React.useState('');
    const [formData, setFormData] = React.useState({
        clientName: '', quantity: '', unitPrice: '', amount: '', notes: ''
    });
    const [invoices, setInvoices] = React.useState([]);
    const [payments, setPayments] = React.useState([]);

    const invoiceTypes = {
        'جلسات': { unit: 'المتر', icon: '🪑' },
        'ط
