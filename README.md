<!DOCTYPE html>
<html lang="km">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ហាងអនឡាញរបស់ខ្ញុំ</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Kantumruy+Pro:wght@100;400;700&display=swap');
        body { font-family: 'Kantumruy Pro', sans-serif; }
        .hide-scroll::-webkit-scrollbar { display: none; }
    </style>
</head>
<body class="bg-slate-50">

    <div id="app" class="max-w-md mx-auto min-h-screen bg-white shadow-2xl relative pb-20">
        <!-- ផ្នែកខាងលើ (Header) -->
        <nav class="sticky top-0 z-40 bg-white/80 backdrop-blur-md border-b p-4 flex justify-between items-center">
            <div class="flex items-center gap-2">
                <div class="bg-blue-600 p-2 rounded-xl shadow-lg">
                    <i class="fas fa-store text-white"></i>
                </div>
                <h1 id="display-shop-name" class="font-bold text-lg text-slate-800">ហាងអនឡាញរបស់ខ្ញុំ</h1>
            </div>
            <button onclick="toggleCart()" class="relative p-2 bg-slate-100 rounded-full">
                <i class="fas fa-shopping-cart text-blue-600"></i>
                <span id="cart-count" class="absolute -top-1 -right-1 bg-red-500 text-white text-[10px] w-5 h-5 rounded-full flex items-center justify-center font-bold border-2 border-white hidden">0</span>
            </button>
        </nav>

        <!-- បញ្ជីទំនិញ (Product Grid) -->
        <div id="product-list" class="p-4 grid grid-cols-2 gap-4">
            <!-- ទំនិញនឹងបង្ហាញនៅទីនេះ -->
        </div>

        <!-- ប៊ូតុង Admin -->
        <button onclick="openAdmin()" class="fixed bottom-6 left-6 z-30 p-4 bg-white shadow-xl rounded-2xl border border-slate-200 text-slate-500 hover:text-blue-600 transition-transform active:scale-90">
            <i class="fas fa-cog text-xl"></i>
        </button>

        <!-- ផ្នែកកន្ត្រកអីវ៉ាន់ (Cart Drawer) -->
        <div id="cart-drawer" class="fixed inset-0 bg-black/60 z-50 hidden flex items-end">
            <div class="bg-white w-full rounded-t-[2rem] p-6 max-h-[90vh] overflow-y-auto">
                <div class="flex justify-between items-center mb-6">
                    <h2 class="font-bold text-xl"><i class="fas fa-shopping-basket text-blue-600 mr-2"></i>កន្ត្រកអីវ៉ាន់</h2>
                    <button onclick="toggleCart()" class="p-2 bg-slate-100 rounded-full"><i class="fas fa-times"></i></button>
                </div>
                
                <div id="cart-items" class="space-y-3 mb-6">
                    <!-- បញ្ជីទំនិញក្នុងកន្ត្រក -->
                </div>

                <div id="order-form" class="space-y-4 border-t pt-4">
                    <div class="space-y-2">
                        <input id="cust-name" type="text" placeholder="ឈ្មោះរបស់អ្នក" class="w-full p-4 bg-slate-50 rounded-2xl border outline-none focus:border-blue-500">
                        <input id="cust-phone" type="text" placeholder="លេខទូរស័ព្ទ" class="w-full p-4 bg-slate-50 rounded-2xl border outline-none focus:border-blue-500">
                        <!-- បន្ថែមប្រអប់អាសយដ្ឋានឡើងវិញ -->
                        <input id="cust-address" type="text" placeholder="អាសយដ្ឋានដឹកជញ្ជូន" class="w-full p-4 bg-slate-50 rounded-2xl border outline-none focus:border-blue-500">
                    </div>
                    
                    <div class="p-4 bg-blue-600 rounded-3xl text-center text-white">
                        <p class="text-[10px] font-bold uppercase mb-2 opacity-80">បង់ប្រាក់តាម ABA</p>
                        <div class="bg-white p-2 rounded-xl inline-block mb-2">
                             <img id="aba-qr-img" src="" class="mx-auto w-44 h-44 object-contain rounded-lg" alt="រូបភាព ABA QR">
                        </div>
                        <p class="font-bold text-xl">សរុប: $<span id="cart-total">0</span></p>
                    </div>

                    <button onclick="submitOrder()" id="btn-order" class="w-full py-4 bg-slate-900 text-white rounded-3xl font-bold text-lg shadow-xl active:scale-95 transition-all">
                        <i class="fas fa-paper-plane mr-2"></i>បញ្ជាក់ការកម្ម៉ង់
                    </button>
                </div>
            </div>
        </div>

        <!-- ផ្ទាំង Admin (Admin Modal) -->
        <div id="admin-modal" class="fixed inset-0 bg-black/80 z-[60] hidden flex items-center justify-center p-4">
            <div class="bg-white w-full max-w-sm rounded-[2rem] p-6 max-h-[85vh] overflow-y-auto">
                <div id="admin-login" class="text-center py-6">
                    <i class="fas fa-lock text-3xl text-blue-600 mb-4"></i>
                    <p class="font-bold mb-4 text-slate-700">បញ្ចូលលេខកូដសម្ងាត់</p>
                    <input id="admin-pass" type="password" class="w-full p-4 bg-slate-50 border rounded-2xl text-center text-xl tracking-[10px] outline-none mb-4" placeholder="****">
                    <button onclick="checkPassword()" class="w-full py-4 bg-blue-600 text-white rounded-2xl font-bold">ផ្ទៀងផ្ទាត់</button>
                    <button onclick="closeAdmin()" class="mt-4 text-slate-400 text-sm">បោះបង់</button>
                </div>

                <div id="admin-content" class="hidden space-y-6">
                    <div class="flex justify-between items-center">
                        <h2 class="font-bold text-lg">ការកំណត់ហាង</h2>
                        <button onclick="closeAdmin()" class="p-2 bg-slate-100 rounded-full"><i class="fas fa-times"></i></button>
                    </div>
                    <div class="space-y-4">
                        <div>
                            <label class="text-xs font-bold text-slate-400 uppercase">ឈ្មោះហាង</label>
                            <input id="input-shop-name" type="text" class="w-full p-3 bg-slate-50 border rounded-xl font-bold mt-1">
                        </div>
                        <div>
                            <label class="text-xs font-bold text-slate-400 uppercase text-blue-600">Link រូបភាព ABA QR</label>
                            <input id="input-qr-url" type="text" class="w-full p-3 bg-slate-50 border rounded-xl font-medium mt-1 text-xs" placeholder="https://image-link.com/qr.jpg">
                        </div>
                    </div>
                    <div>
                        <div class="flex justify-between items-center mb-2 border-t pt-4">
                            <label class="text-xs font-bold text-slate-400 uppercase">បញ្ជីទំនិញ</label>
                            <button onclick="addNewProduct()" class="text-blue-600 text-xs font-bold">+ បន្ថែមថ្មី</button>
                        </div>
                        <div id="admin-product-list" class="space-y-3"></div>
                    </div>
                    <button onclick="saveSettings()" class="w-full py-4 bg-blue-600 text-white rounded-2xl font-bold shadow-lg">រក្សាទុកការផ្លាស់ប្តូរ</button>
                </div>
            </div>
        </div>

        <!-- ផ្ទាំងជោគជ័យ (Success Screen) -->
        <div id="success-screen" class="fixed inset-0 bg-white z-[100] hidden flex flex-col items-center justify-center p-10 text-center">
            <div class="w-20 h-20 bg-green-100 text-green-500 rounded-full flex items-center justify-center mb-6">
                <i class="fas fa-check text-4xl"></i>
            </div>
            <h2 class="text-2xl font-bold mb-2">ការកម្ម៉ង់ជោគជ័យ!</h2>
            <p class="text-slate-500">ព័ត៌មានត្រូវបានផ្ញើទៅកាន់តេឡេក្រាមរួចរាល់។</p>
            <button onclick="location.reload()" class="mt-8 px-8 py-3 bg-slate-900 text-white rounded-2xl font-bold">បន្តទិញអីវ៉ាន់</button>
        </div>
    </div>

    <script>
        const ADMIN_PASS = "1234";
        const BOT_TOKEN = "8313263576:AAEqP3T5ycuQP0bi6k0NTmJYbeVyBJCGBbY";
        const CHAT_ID = "1859589466";

        let shopName = "ហាងអនឡាញរបស់ខ្ញុំ";
        let qrImageUrl = "https://placehold.co/400x400/0056b3/white?text=ABA+QR"; 
        
        let products = [
            { id: 1, name: "អាវយឺតដៃខ្លី Premium", price: 12, image: "https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=400" },
            { id: 2, name: "ស្បែកជើងប៉ាត់តា Sport", price: 45, image: "https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=400" }
        ];
        let cart = [];

        function renderProducts() {
            const list = document.getElementById('product-list');
            list.innerHTML = products.map(p => `
                <div class="bg-white rounded-3xl shadow-sm border border-slate-100 overflow-hidden flex flex-col">
                    <img src="${p.image}" class="w-full aspect-square object-cover">
                    <div class="p-3 flex flex-col flex-grow">
                        <h3 class="font-bold text-xs h-8 line-clamp-2 text-slate-700 leading-tight mb-2">${p.name}</h3>
                        <div class="flex justify-between items-center mt-auto">
                            <span class="font-bold text-blue-600">$${p.price}</span>
                            <button onclick="addToCart(${p.id})" class="bg-blue-600 text-white w-8 h-8 rounded-lg flex items-center justify-center">
                                <i class="fas fa-plus text-xs"></i>
                            </button>
                        </div>
                    </div>
                </div>
            `).join('');
            document.getElementById('display-shop-name').innerText = shopName;
        }

        function addToCart(id) {
            const product = products.find(p => p.id === id);
            const exist = cart.find(i => i.id === id);
            if (exist) { exist.qty++; } else { cart.push({ ...product, qty: 1 }); }
            updateCartUI();
        }

        function updateCartUI() {
            const count = cart.reduce((a, b) => a + b.qty, 0);
            const total = cart.reduce((a, b) => a + (b.price * b.qty), 0);
            const badge = document.getElementById('cart-count');
            badge.innerText = count;
            badge.classList.toggle('hidden', count === 0);

            const itemsContainer = document.getElementById('cart-items');
            itemsContainer.innerHTML = cart.length === 0 ? `<p class="text-center text-slate-400 py-10 italic text-sm">មិនទាន់មានទំនិញ</p>` :
            cart.map(i => `
                <div class="flex gap-3 items-center bg-slate-50 p-3 rounded-2xl">
                    <img src="${i.image}" class="w-12 h-12 rounded-lg object-cover">
                    <div class="flex-grow">
                        <p class="text-[10px] font-bold uppercase truncate w-32">${i.name}</p>
                        <p class="text-blue-600 font-bold">$${i.price * i.qty}</p>
                    </div>
                    <div class="flex items-center gap-2 bg-white rounded-lg p-1 border">
                        <button onclick="changeQty(${i.id}, -1)" class="px-1 text-[10px]"><i class="fas fa-minus"></i></button>
                        <span class="text-xs font-bold w-4 text-center">${i.qty}</span>
                        <button onclick="changeQty(${i.id}, 1)" class="px-1 text-[10px]"><i class="fas fa-plus"></i></button>
                    </div>
                </div>
            `).join('');

            document.getElementById('cart-total').innerText = total;
            document.getElementById('aba-qr-img').src = qrImageUrl;
        }

        function changeQty(id, delta) {
            const item = cart.find(i => i.id === id);
            item.qty += delta;
            if (item.qty <= 0) cart = cart.filter(i => i.id !== id);
            updateCartUI();
        }

        function toggleCart() {
            document.getElementById('cart-drawer').classList.toggle('hidden');
            if(!document.getElementById('cart-drawer').classList.contains('hidden')) updateCartUI();
        }

        function openAdmin() {
            document.getElementById('admin-modal').classList.remove('hidden');
            document.getElementById('admin-login').classList.remove('hidden');
            document.getElementById('admin-content').classList.add('hidden');
        }

        function closeAdmin() { document.getElementById('admin-modal').classList.add('hidden'); }

        function checkPassword() {
            if (document.getElementById('admin-pass').value === ADMIN_PASS) {
                document.getElementById('admin-login').classList.add('hidden');
                document.getElementById('admin-content').classList.remove('hidden');
                document.getElementById('input-shop-name').value = shopName;
                document.getElementById('input-qr-url').value = qrImageUrl;
                renderAdminProducts();
            } else { alert("លេខកូដមិនត្រឹមត្រូវ!"); }
        }

        function renderAdminProducts() {
            const list = document.getElementById('admin-product-list');
            list.innerHTML = products.map((p, idx) => `
                <div class="p-3 bg-slate-50 rounded-xl border space-y-2">
                    <div class="flex gap-2 text-xs">
                        <input onchange="updateProduct(${idx}, 'name', this.value)" value="${p.name}" class="flex-grow p-2 border rounded" placeholder="ឈ្មោះ">
                        <input onchange="updateProduct(${idx}, 'price', this.value)" value="${p.price}" type="number" class="w-16 p-2 border rounded" placeholder="$">
                        <button onclick="deleteProduct(${idx})" class="text-red-500"><i class="fas fa-trash"></i></button>
                    </div>
                </div>
            `).join('');
        }

        function updateProduct(idx, key, val) { products[idx][key] = key === 'price' ? Number(val) : val; }
        function deleteProduct(idx) { products.splice(idx, 1); renderAdminProducts(); }
        function addNewProduct() { products.push({ id: Date.now(), name: "ទំនិញថ្មី", price: 0, image: "https://via.placeholder.com/400" }); renderAdminProducts(); }

        function saveSettings() {
            shopName = document.getElementById('input-shop-name').value;
            qrImageUrl = document.getElementById('input-qr-url').value;
            renderProducts();
            closeAdmin();
        }

        async function submitOrder() {
            const name = document.getElementById('cust-name').value;
            const phone = document.getElementById('cust-phone').value;
            const address = document.getElementById('cust-address').value;

            if (!name || !phone || !address || cart.length === 0) return alert("សូមបំពេញព័ត៌មានឱ្យគ្រប់គ្រាន់!");

            const btn = document.getElementById('btn-order');
            btn.disabled = true; btn.innerText = "កំពុងបញ្ជូន...";

            const itemsText = cart.map(i => `🛒 ${i.name} (${i.qty}x) = $${i.price * i.qty}`).join('\n');
            const total = cart.reduce((a, b) => a + (b.price * b.qty), 0);
            const message = `🔔 **កម្ម៉ង់ថ្មីពី ${shopName}**\n👤 ភ្ញៀវ: ${name}\n📞 លេខ: ${phone}\n📍 អាសយដ្ឋាន: ${address}\n📦 ទំនិញ:\n${itemsText}\n💰 **សរុប: $${total}**`;

            try {
                await fetch(`https://api.telegram.org/bot${BOT_TOKEN}/sendMessage`, {
                    method: 'POST',
                    headers: { 'Content-Type': 'application/json' },
                    body: JSON.stringify({ chat_id: CHAT_ID, text: message, parse_mode: 'Markdown' })
                });
                document.getElementById('success-screen').classList.remove('hidden');
            } catch (e) { alert("បញ្ហាបច្ចេកទេស Telegram!"); } finally { btn.disabled = false; }
        }

        window.onload = renderProducts;
    </script>
</body>
</html>
