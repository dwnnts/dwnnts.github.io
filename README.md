Dawn — dwnnts • Danao City, Cebu
Minimal pastel portfolio, maximal serverless infra.

Live Sites:

CloudFront: https://d26ngldhxh2u3d.cloudfront.net
GitHub Pages: https://dwnnts.github.io
About:
I'm Dawn, founder of dwnnts. I build fast, minimal, responsive websites that work on iPhone Safari. Based in Danao, shipping globally. Open for internships / freelance.

What I shipped this week:

Serverless Portfolio — S3 + CloudFront CDN (33 edge locations). Pastel minimal, fully responsive.
Live Visitor Counter — AWS Lambda Python 3.12 + DynamoDB pay-per-request. Your view = +1.
QR Connect System — 5 working QR codes.
Stack:
S3, CloudFront, Lambda, DynamoDB, Python 3.12, IAM, Route53

Connect:

GitHub: https://github.com/dwnnts
LinkedIn: https://www.linkedin.com/in/trisha-dawn-salazar-951989188/
Instagram: https://instagram.com/dwnnts
Email: trishadawnsalazar@gmail.com
Portfolio: https://d26ngldhxh2u3d.cloudfront.net
How to run:
Just open index.html - no build step

S3 Deploy:

Code
aws s3 cp index.html s3://dwnnts-portfolio-2026/ --cache-control "no-cache"
aws cloudfront create-invalidation --distribution-id ESHEODUKZZ7AY --paths "/*"
Lambda Code:

Python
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

11 lines hidden
Design:

Colors: #fdfbf7 cream, #ffddd2 peach, #d8e2dc sage, #dbe7f5 blue
Fonts: Instrument Serif + Geist + Geist Mono
Fully responsive + Safari-safe
© 2026 DWNNTS • Danao City, Cebu

