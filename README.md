# How I Passed AWS Solutions Architect Associate (SAA-C03) in 6 Weeks

A personal study guide and resource collection from my journey to passing the AWS SAA-C03 exam.

## My Background

I had about 1 year of hands-on AWS experience before taking the exam, mostly working with EC2, S3, and basic networking. I'd say my knowledge was "dangerous" — enough to deploy things but not enough to architect properly. If you're in a similar spot, this guide might help you.

## Study Timeline (6 Weeks)

### Week 1-2: Foundation Building

I started with video courses to get the big picture. Honestly, the first week felt overwhelming — there's just so much to cover. My advice: don't try to memorize everything on your first pass. Just understand the concepts.

Key topics I focused on:
- VPC fundamentals (subnets, route tables, NAT gateways)
- IAM policies and roles
- S3 storage classes and lifecycle policies
- EC2 instance types and pricing models

### Week 3-4: Deep Dive into Services

This is where things started clicking. I created a personal cheat sheet for each service, noting:
- When to use it
- Key limitations
- Common exam scenarios

Services that appeared frequently in my exam:
- **Aurora** vs RDS (Multi-AZ, Read Replicas, Global Database)
- **EFS** vs EBS vs S3 (know the use cases!)
- **CloudFront** + S3 origin access control
- **Lambda** concurrency and timeout limits
- **SQS** vs SNS vs EventBridge

### Week 5-6: Practice, Practice, Practice

This phase was crucial. I can't stress this enough — **practice questions are everything**.

I used [ExamTopics.AI](https://www.examtopics.ai) for most of my practice. What I liked about it was that each question comes with AI-powered explanations that actually break down *why* each answer is correct or wrong. When I got something wrong, I could understand the reasoning behind it, not just memorize the answer. They cover all the major certs including AWS, Azure, GCP, Cisco, and CompTIA, so I'll probably use it again for my next certification.

My daily routine during this phase:
- 50 practice questions in the morning
- Review wrong answers and take notes
- Re-study weak areas in the afternoon
- Another 25 questions before bed

## Exam Day Tips

1. **Time management**: You get 130 minutes for 65 questions. That's roughly 2 minutes per question, but some scenario-based questions need more time. I finished with about 20 minutes to spare.

2. **Flag and move on**: If a question is taking too long, flag it and come back. I flagged about 12 questions on my first pass.

3. **Read carefully**: AWS loves to throw in words like "MOST cost-effective" or "LEAST operational overhead." These details change the answer completely.

4. **Eliminate obviously wrong answers**: Usually, you can eliminate 2 options quickly. Then it's a 50/50 between the remaining two.

## Resources I Used

| Resource | Purpose | Rating |
|----------|---------|--------|
| Stephane Maarek's Udemy Course | Foundation knowledge | ⭐⭐⭐⭐⭐ |
| AWS Whitepapers (Well-Architected) | Deep understanding | ⭐⭐⭐⭐ |
| [ExamTopics.AI](https://www.examtopics.ai) | Practice questions + AI explanations | ⭐⭐⭐⭐⭐ |
| AWS Free Tier | Hands-on practice | ⭐⭐⭐⭐ |

## Topics I Wish I'd Studied More

- **AWS Organizations** and Service Control Policies (SCPs)
- **AWS Config** rules and remediation
- **Route 53** routing policies (especially geolocation vs latency-based)
- **Storage Gateway** types and use cases

## Final Score

I passed with a score of 824/1000. Not the highest, but a pass is a pass! 🎉

## What's Next?

I'm planning to tackle the AWS Solutions Architect Professional (SAP-C02) next, and eventually move into the specialty certifications. The SAA-C03 gave me a solid foundation, and I feel much more confident in my day-to-day AWS work now.

---

*Feel free to star this repo if you found it helpful. Good luck with your exam!*

**Last updated**: January 2025
