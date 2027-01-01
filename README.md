[![Minjoo Suh — 2026 GitHub recap with 932 contributions across 125 active days](https://raw.githubusercontent.com/MINJOOOONG/MINJOOOONG/e994d7cf35165f6bc61f41c2eb70075213d325be/assets/recap-2026.svg)](https://github.com/MINJOOOONG?tab=overview&from=2026-01-01&to=2026-12-31)

<p align="center">
  <a href="https://portfolio-minjoo.vercel.app/portfolio#projects">Portfolio</a> &nbsp; ♡ &nbsp;
  <a href="https://joodev-sandy.vercel.app/">Dev blog</a> &nbsp; ♡ &nbsp;
  <a href="https://portfolio-minjoo.vercel.app/portfolio#contact">Say hello</a>
</p>

# 🎀 Minjoo’s Profile Card  //  README.md

> I write the code, try to break it, and feed the animals along the way. 🐾

<p align="center">
  <a href="https://www.gitanimals.org/en_US?utm_medium=image&amp;utm_source=MINJOOOONG&amp;utm_content=farm"><img src="https://render.gitanimals.org/farms/MINJOOOONG" width="620" alt="Minjoo's GitAnimals farm"></a>
</p>

## 🐰 `about_me.card`

Hi, I’m **Minjoo Suh**, a software developer based in **Seoul, Korea**. I build web apps with **TypeScript and Next.js** and backend services with **Java and Spring Boot**. My work in QA shapes the way I design and test them.

I like figuring out which parts of a feature need a model and which ones I can check in code. For example, I use AI to draft reviews from photos and firsthand notes, then run a separate validator to count images, check required keywords, and flag missing links.

At **Toss**, I tested shopping flows across iOS, Android, and the web. At **Thoth AI**, I coach three Korean-language reviewers and train new QA teammates. When two reviewers disagree, I compare the cases side by side and document the detail that changes the decision.

## 🧸 `my_toolbox.json`

```json
{
  "web": ["TypeScript", "React", "Next.js", "Node.js"],
  "backend": ["Java 21", "Spring Boot", "Spring Batch"],
  "data": ["MySQL", "Redis", "Apache Kafka"],
  "testing": ["JUnit 5", "Testcontainers", "TestRail", "Jira"]
}
```

## 💌 `how_i_work.md`

**What happens if a payment callback arrives while the user’s request is still running?**

That’s a race condition I tested in a Spring Boot checkout flow. I used `ExecutorService` to run requests on separate threads and `CountDownLatch` to release them together. With MySQL running in Testcontainers, I could inspect the final database state after both requests finished.

I also think about retries. In a Kafka consumer, I store an idempotency key for each processed event so the same event can’t trigger the update twice.

```bash
$ cat weekend.txt
A hot spring, a game of TFT, and a side project that was
supposed to take just one afternoon.
```

<p align="center">🌷 <a href="https://portfolio-minjoo.vercel.app/portfolio#projects">Explore my portfolio</a> · <a href="https://portfolio-minjoo.vercel.app/portfolio#contact">Get in touch</a> 🌷</p>
