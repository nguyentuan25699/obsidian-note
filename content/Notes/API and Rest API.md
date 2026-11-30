---
date: 2026-07-09
type: note
tags:
  - backend
draft: false
related:
  - "[[Backend MOC]]"
---

## 1. What is API
- API: Application programing interface
- Set of programming code that enables data transmission between one software product and another.
- It also contains the terms of this data exchange.
![[Pasted image 20260708110433.png]]
___

## 2. What is REST, RESTful API
- REST: REpresentational State Transfer is a software architectural style that defines a set of constraints to be used for creating Web services
- RESTful API are APIs that follow REST architectures and rules.
![[Pasted image 20260708110724.png]]

![[Pasted image 20260708110943.png]]
___

## 3. How does RESTful API work?
![[Pasted image 20260708111103.png]]
___

## 4. REST constraints
- Client-server architecture
![[Pasted image 20260708111424.png]]

- Statelessness
![[Pasted image 20260708111559.png]]

- Cacheability
![[Pasted image 20260708111633.png]]

- Layered system
![[Pasted image 20260708111645.png]]

- Uniform interface
	- Resource identification in requests
	- Resource manipulation through representations
	- Self-descriptive messages
	- Hypermedia as the engine of application state
___

## 5. Advantages & disadvantages of REST, RESTful API
### Advantages:
- Gain desirable non-functional requirements such as: performance, scalability, simplicity, modifiability, visibility, portability, and reliability.

### Disadvantages:
- Security and authentication may not be guaranteed by SOAP(stateless).

## Liên quan
- [[API]] — khái niệm API chung
- [[Request - Response]] — REST dựa trên HTTP request/response

*Mục "Liên quan" do Claude thêm · 2026-11-30*
