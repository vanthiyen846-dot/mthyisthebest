<!DOCTYPE html>
<html>
<head>
    <title>Test Quan Ly Sach</title>
</head>
<body>
    <div class="book-card">
        <h2 id="book-title">Lập trình JavaScript</h2>
        <p>Số lượng còn lại: <strong id="stock-count">10</strong></p>
        
        <button onclick="borrowBook()">Mượn sách</button>
        <button onclick="returnBook()">Trả sách</button>
        
        <p id="message" style="color: red;"></p>
    </div>

    <script>
        let book = { stock: 10 };

        function updateUI() {
            document.getElementById('stock-count').innerText = book.stock;
        }

        function borrowBook() {
            const message = document.getElementById('message');
            if (book.stock > 0) {
                book.stock--;
                updateUI();
                message.innerText = "";
            } else {
                message.innerText = "Xin lỗi, sách đã hết!";
            }
        }

        function returnBook() {
            book.stock++;
            updateUI();
            document.getElementById('message').innerText = ""; 
        }
    </script>
</body>
</html>
