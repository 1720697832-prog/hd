[Uploading spill.html…]()
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>
</head>
<body>

</body>
</html>
from flask import Flask, render_template_string

app = Flask(__name__)

# 定义HTML模板，设计风格简约大方，突出个人信息
HTML_TEMPLATE = '''
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>韩东 - 个人介绍</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: "Microsoft YaHei", sans-serif;
        }

        body {
            background-color: #f5f5f5;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            padding: 20px;
        }

        .card {
            background-color: white;
            width: 100%;
            max-width: 600px;
            padding: 40px;
            border-radius: 12px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
            border: 1px solid #eee;
        }

        .header {
            text-align: center;
            margin-bottom: 30px;
            border-bottom: 2px solid #0066cc;
            padding-bottom: 20px;
        }

        .name {
            font-size: 2.2rem;
            color: #333;
            margin-bottom: 10px;
            font-weight: 600;
        }

        .info-section {
            margin: 20px 0;
            line-height: 1.8;
        }

        .info-item {
            font-size: 1.1rem;
            color: #555;
            margin: 15px 0;
            display: flex;
            align-items: center;
        }

        .info-item i {
            color: #0066cc;
            margin-right: 12px;
            font-size: 1.2rem;
        }

        .label {
            font-weight: 500;
            color: #333;
            min-width: 80px;
        }

        .footer {
            margin-top: 30px;
            text-align: center;
            color: #999;
            font-size: 0.9rem;
            padding-top: 20px;
            border-top: 1px solid #eee;
        }

        /* 响应式适配 */
        @media (max-width: 480px) {
            .card {
                padding: 25px;
            }
            .name {
                font-size: 1.8rem;
            }
            .info-item {
                font-size: 1rem;
                flex-direction: column;
                align-items: flex-start;
            }
            .label {
                margin-bottom: 5px;
            }
        }
    </style>
    <!-- 引入图标库 -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
</head>
<body>
    <div class="card">
        <div class="header">
            <h1 class="name">韩东</h1>
            <p style="color: #666; font-size: 1.1rem;">工业设计专业 · 在校学生</p>
        </div>

        <div class="info-section">
            <div class="info-item">
                <i class="fas fa-university"></i>
                <span class="label">学校：</span>
                <span>山东建筑大学</span>
            </div>

            <div class="info-item">
                <i class="fas fa-book"></i>
                <span class="label">专业：</span>
                <span>工业设计</span>
            </div>

            <div class="info-item">
                <i class="fas fa-phone"></i>
                <span class="label">电话：</span>
                <span>18963196290</span>
            </div>
        </div>

        <div class="footer">
            <p>个人介绍页面 © 2025</p>
        </div>
    </div>
</body>
</html>
'''

@app.route('/')
def personal_intro():
    """个人介绍主页"""
    return render_template_string(HTML_TEMPLATE)

if __name__ == '__main__':
    # 启动Flask应用，调试模式开启
    app.run(debug=True, host='0.0.0.0', port=5000)
