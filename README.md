# Task 2: Analyze a Phishing Email Sample

## Objective
Identify phishing characteristics in a suspicious email sample and produce
a report listing the phishing indicators found.

## Disclaimer
The email sample used here is a fictional example created for this training
exercise. All domains and addresses are fabricated or use reserved IP ranges
and do not belong to Flipkart or any real organization.

## Tools Used
- Text editor (sample email and headers saved as .txt files)
- Google Admin Toolbox - Messageheader (online header analyzer)

## What I Did
1. Created a sample phishing email impersonating Flipkart (`sample_email.txt`)
   along with its email headers (`sample_headers.txt`).
2. Examined the sender's address for spoofing (lookalike domain, mismatched
   Reply-To and Return-Path).
3. Ran the headers through an online header analyzer and checked
   SPF/DKIM/DMARC results and the originating server.
4. Identified the suspicious link (mismatched display text vs. real URL)
   and the suspicious .exe attachment, without clicking or opening either.
5. Noted urgent/threatening language and spelling/grammar errors in the body.
6. Summarized all findings in `phishing_analysis_report.md`.

## Key Findings (summary)
- Sender domain does not match Flipkart's real domain.
- SPF, DKIM and DMARC all fail.
- The verification link points to an unrelated domain.
- The attachment is an executable disguised as a verification form.
- Urgent, threatening language is used to pressure quick action.
- Multiple spelling and grammar errors are present.

See `phishing_analysis_report.md` for the full indicator table and analysis.

## Files
- `sample_email.txt`: the fictional phishing email sample
- `sample_headers.txt`: the email's headers used for the header analysis
- `phishing_analysis_report.md`: full report with indicators, header
  analysis, social engineering tactics and recommended actions
- `screenshots/`: screenshot(s) of the header analyzer output (if added)

## Interview Questions (short answers)
1. **Phishing:** tricking people with fake messages or websites to steal
   credentials, money, or data.
2. **Identifying a phishing email:** check the sender domain, look for
   urgent language, mismatched links, suspicious attachments, and
   spelling/grammar errors.
3. **Email spoofing:** forging the sender address so an email appears to
   come from a trusted source.
4. **Why dangerous:** they lead to credential theft, malware infection,
   financial fraud, and data breaches.
5. **Verifying sender authenticity:** check SPF/DKIM/DMARC results in the
   headers, and contact the organization directly through its official
   website rather than the email.
6. **Header analysis tools:** Google Admin Toolbox - Messageheader,
   MXToolbox Email Header Analyzer.
7. **Actions on suspected phishing:** do not click or open attachments,
   report it as phishing, delete it, and change passwords/enable MFA if
   you interacted with it.
8. **Social engineering in phishing:** attackers use urgency, fear,
   authority (impersonating trusted brands), and rewards to manipulate
   victims into acting without thinking.
