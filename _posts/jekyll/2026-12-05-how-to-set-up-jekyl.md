---
layout: post
title: "Jekyll set up"
date: 2026-12-05 10:05:07 +1100
categories: jekyll
---

# jekyll 셋업 방법

## 1 Jekyll 젬 설치 및 새 사이트 틀 생성

```bash
cd ~/경로/사용자명.github.io
gem install jekyll bundler
jekyll new . --force
```

## 2 Gemfile과 \_config.yml에서 minima 연결 확인

- [minima 사이트](https://github.com/jekyll/minima)에서 말한 설정되로 되어있는지 확인하기

## 3. \_congfigure.yml 에서 title 과 email 등 기본적인 설정 변경하기

```yml
title: Your blog title
email: emailaccount@gmail.com
description: >- # this means to ignore newlines until "baseurl:"
  Write an awesome description for your new site here. You can edit this
  line in _config.yml. It will appear in your document head meta (for
  Google search results) and in your feed.xml site description.
baseurl: "" # the subpath of your site, e.g. /blog
url: "" # the base hostname & protocol for your site, e.g. http://example.com
twitter_username: jekyllrb
github_username: github_username
```

## 3 의존성 설치 및 로컬 서버 실행

```bash
bundle install
bundle exec jekyll serve
```
