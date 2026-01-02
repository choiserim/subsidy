<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>고용지원금 모의 계산기</title>
    <style>
        :root {
            --primary-color: #4a90e2;
            --bg-color: #f4f7f9;
            --card-bg: #ffffff;
        }
        body { font-family: 'Pretendard', sans-serif; background-color: var(--bg-color); display: flex; justify-content: center; padding: 40px; }
        .container { background: var(--card-bg); padding: 30px; border-radius: 12px; box-shadow: 0 4px 20px rgba(0,0,0,0.1); width: 100%; max-width: 500px; }
        h2 { text-align: center; color: #333; margin-bottom: 25px; }
        .form-group { margin-bottom: 15px; }
        label { display: block; margin-bottom: 8px; font-weight: bold; color: #555; }
        select, input { width: 100%; padding: 12px; border: 1px solid #ddd; border-radius: 8px; box-sizing: border-box; font-size: 16px; }
        button { width: 100%; padding: 15px; background-color: var(--primary-color); color: white; border: none; border-radius: 8px; font-size: 18px; cursor: pointer; transition: background 0.3s; margin-top: 20px; }
        button:hover { background-color: #357abd; }
        #result { margin-top: 25px; padding: 20px; border-radius: 8px; background: #eef6ff; display: none; }
        .result-title { font-weight: bold; font-size: 18px; color: var(--primary-color); margin-bottom: 10px; }
        .result-val { font-size: 24px; font-weight: 800; color: #333; }
    </style>
</head>
<body>

<div class="container">
    <h2>💰 고용지원금 계산기</h2>
    
    <div class="form-group">
        <label>지원금 종류 선택</label>
        <select id="type">
            <option value="youth">청년 일자리 도약 장려금 (월 60만원)</option>
            <option value="senior">신중년 적합직무 (월 80만원)</option>
            <option value="disabled">장애인 고용 장려금 (월 50만원)</option>
        </select>
    </div>

    <div class="form-group">
        <label>신규 채용 인원 (명)</label>
        <input type="number" id="count" placeholder="예: 2" min="1">
    </div>

    <div class="form-group">
        <label>지원 기간 (개월)</label>
        <input type="number" id="period" placeholder="예: 12" min="1" max="24">
    </div>

    <button onclick="calculate()">예상 지원금 계산하기</button>

    <div id="result">
        <div class="result-title">최대 예상 지원금</div>
        <div class="result-val" id="totalAmount">0원</div>
        <p id="desc" style="font-size: 13px; color: #777; margin-top: 10px;"></p>
    </div>
</div>

<script>
    function calculate() {
        const type = document.getElementById('type').value;
        const count = document.getElementById('count').value;
        const period = document.getElementById('period').value;
        
        if(!count || !period) {
            alert("인원과 기간을 입력해주세요.");
            return;
        }

        let monthlyRate = 0;
        let typeName = "";

        // 지원금 종류별 단가 설정 (실제 정책에 따라 수정 가능)
        switch(type) {
            case 'youth':
                monthlyRate = 600000;
                typeName = "청년 일자리 도약 장려금";
                break;
            case 'senior':
                monthlyRate = 800000;
                typeName = "신중년 적합직무 지원금";
                break;
            case 'disabled':
                monthlyRate = 500000;
                typeName = "장애인 고용 장려금";
                break;
        }

        const total = monthlyRate * count * period;
        
        // 결과 표시
        const resultDiv = document.getElementById('result');
        const totalDisplay = document.getElementById('totalAmount');
        const descDisplay = document.getElementById('desc');

        resultDiv.style.display = 'block';
        totalDisplay.innerText = new Intl.NumberFormat('ko-KR', { style: 'currency', currency: 'KRW' }).format(total);
        descDisplay.innerText = `* ${typeName} 기준으로 인당 월 ${monthlyRate.toLocaleString()}원이 계산되었습니다. 실제 심사 결과에 따라 달라질 수 있습니다.`;
    }
</script>

</body>
</html>
