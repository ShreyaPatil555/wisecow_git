cd /root/wisecow_git
cat > app.py << 'EOF'
from flask import Flask
import subprocess
import cowsay

app = Flask(__name__)

@app.route('/')
def wisecow():
    fortune = subprocess.getoutput("fortune")
    return cowsay.get_output_string('cow', fortune)

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=4499)
EOF
cat > Dockerfile << 'EOF'
FROM python:3.9-slim

WORKDIR /app

RUN apt-get update && apt-get install -y fortune-mod && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 4499

CMD ["python", "app.py"]
EOF
