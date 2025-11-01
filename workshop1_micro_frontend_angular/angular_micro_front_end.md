# micro front-end

- microfront-end có thể tương tác với đa dạng microservice

## drawbacks
- complex preparation
- more complex end to end testing
- more variety standards, I want this kind of service, other kind of service, other difference style, hard to have a general standard
- documentation relevance, very challenging, hard for other team to understand, no need to react out main team to understand, just only read document, but it still hard
- hard about knowledge, and concept, very hard to know if we need or not, it will be more easy for us to have a small demo

## when we use microfront-end
- technologically diversified teams, for more country in every team in every country, no need dependence for other team in other country
- Multi-language teams, when issues is depend each other
- When use micro front-end team will become very large, 
- Limited resources, if we have angular and vue but not have react employee, we can reuse angular and vue for us --> no understand

## when not
- 1 mil users, architecture of micro front-end very big
- if app is small, a few component so no need
- not support seo critical , absolutely micro front-end not good
- and short-lived projects, 1 good structure for microfront-end make 6 month, why 6 month, because we build an app, client no need to build anything from beginning, they no need to build anything relative to code, to technical, client only need to build content
- for example client only need landing page, sale page --> no need micro, only monolit isok

## micro-frontend patterns
- mõi router 1 team khác nhau, micro-app: segmentation by routes
- micro-front-end with iFrames: Strong native isolation  -> vietsov
- micro-front-end with app shell
- micro-front-end with bit components: universal composability
- micro-front-end with npm: modular developement ith npm packages  -> ncc
- module federation: dynamic runtime loading
  - là cái anh nói hiện tại
- backend to front-end bff

## module federation: dynamic runtime loading
- import compoennts acros indepen

## best practices:
- required version, same ver for all, forces
- share dependencies of shared libraries
- make the shell provie global services the loaded micro front-end need
- never expose the appmodule via Modules  
- **singleton: true** nhớ nhớ nhớ


## qa
Có chỉ rõ ràng ranh giới ownership giữa các team không? Ai chịu trách nhiệm cho UX/CI chung?

- lấy qua api màu gì, lưu trong db

- Strategy quản lý version của shared libs như React/Angular/UILib là gì? Làm sao tránh breaking khi nhiều micro-apps chạy cùng lúc?

coontrol theo mỗi reaning, buildle về js hết, khi budle về js thì ver ko còn quan trọng

- state management chung, 