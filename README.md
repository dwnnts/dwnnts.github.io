Dawn — dwnnts • Danao City, Cebu
Minimal pastel portfolio, maximal serverless infra.

Live Sites:

🌐 CloudFront: https://d26ngldhxh2u3d.cloudfront.net
🌐 GitHub Pages: https://dwnnts.github.io (after you push)
AWS
Status
Location

👋 About
I'm Dawn, founder of dwnnts. I build fast, minimal, responsive websites that work on iPhone Safari — not just Chrome. Based in Danao, shipping globally.

Currently learning AWS Cloud + Serverless and open for internships / freelance.

🚀 What I shipped this week
Serverless Portfolio — S3 static hosting + CloudFront CDN (33 edge locations). Pastel minimal design, fully responsive. Cost: $0.02/mo.
Live Visitor Counter — AWS Lambda (Python 3.12) + DynamoDB pay-per-request. Real-time count. Your view = +1.
Lambda URL: https://7zrceeyv6dze3yw7fcmw235oha0wgexm.lambda-url.ap-southeast-1.on.aws/
Table: dwnnts-visitor-count
QR Connect System — 5 working QR codes for GitHub, LinkedIn, Instagram, Email, Portfolio.
🛠️ Stack
S3 CloudFront Lambda DynamoDB Python 3.12 IAM Route53 HTML/CSS/JS Geist + Instrument Serif

🔗 Connect — Scan or Click
Handle	Link	QR
GitHub	@dwnnts	qr_github.png
LinkedIn	Trisha Dawn Salazar	qr_linkedin.png
Instagram	@dwnnts	qr_instagram.png
Email	trishadawnsalazar@gmail.com	qr_email.png
Portfolio	CloudFront Live	qr_portfolio.png
All QR codes are working — test with your phone camera.

📦 How to run this repo
bash
# Just open index.html - no build step
open index.html
# or serve
python -m http.server 8000
S3 Deploy:

bash
aws s3 cp index.html s3://dwnnts-portfolio-2026/ --cache-control "no-cache"
aws cloudfront create-invalidation --distribution-id ESHEODUKZZ7AY --paths "/*"
Lambda Code (dwnnts-visitor-counter):

python
import boto3, json
dynamodb = boto3.resource('dynamodb', region_name='ap-southeast-1')
table = dynamodb.Table('dwnnts-visitor-count')
def lambda_handler(event, context):
    resp = table.update_item(
        Key={'id': 'visitors'},
        UpdateExpression='ADD #c :inc',
        ExpressionAttributeNames={'#c': 'count'},
        ExpressionAttributeValues={':inc': 1},
        ReturnValues='UPDATED_NEW'
    )
    return {
        'statusCode': 200,
        'headers': {'Access-Control-Allow-Origin': '*'},
        'body': json.dumps({'count': int(resp['Attributes']['count'])})
    }
🎨 Design
Pastel palette: #fdfbf7 (cream), #ffddd2 (peach), #d8e2dc (sage), #dbe7f5 (blue)
Fonts: Instrument Serif + Geist + Geist Mono
Fully responsive + Safari-safe
Inspired by Linear / Stripe editorial minimal
© 2026 DWNNTS • Danao City, Cebu • Built with pastel & serverless • No WordPress was harmed
