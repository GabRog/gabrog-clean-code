Uncle Bob

Naming conventions

## DRY - Don't Repeat Yourself

Rule: Avoid duplicating code.

Bad
```typescript
function getUserFullName(user: { firstName: string; lastName: string }) {
	return user.firstName + ' ' + user.lastName;  
}  
function getAuthorFullName(author: { firstName: string; lastName: string ) {  
	return author.firstName + ' ' + author.lastName;  
}
```

Good
```typescript
type Name = { firstName: string; lastName: string };  
function getFullName(person: Name) {  
	return `${person.firstName} ${person.lastName}`;  
}
```

## AHA - Avoid Hasty Abstractions

Rule: Don't abstract unless duplication becomes pain

Bad

```typescript
function handleEvent(type: 'click' | 'hover') {  
	if (type === 'click') {  
	// click logic  
	} else if (type === 'hover') {  
	// hover logic  
	}  
}
```

Better (when patterns emerge):

```typescript
function handleClick() { /* click logic */ }  
function handleHover() { /* hover logic */ }
```

## KISS - Keep It Simple, Stupid

Rule: Don't be clever - be clear.

Bad: Complex
```typescript
if ((user && user.isActive && user.role === 'admin') || user?.isSuperAdmin) {  
	// complex conditional  
}
```

Better: Simple

```typescript
function isAdmin(user: User): boolean {  
	return user.isSuperAdmin || (user.isActive && user.role === 'admin');  
}  

if (isAdmin(user)) { /* ... */ }
```

## YAGNI — You Aren’t Gonna Need It

Rule: Don't build features just in case.

Bad: 
```typescript
function generateReport(data: any, includeStats = true, includeSummary = true) {  
	// unused optional features  
}
```

Good:
```typescript
function generateReport(data: any) {  
	// focus on current needs  
}
```

## SOLID Principles

// TODO

# Law of Demeter

Rule: Only talk to your immediate neighbors

Bad:
```typescript
const email = order.customer.contact.email;
```

Good:
```typescript
class Order {  
	getCustomerEmail(): string {  
		return this.customer.getEmail();  
	}  
}  
  
const email = order.getCustomerEmail();
```

## Separation of Concerns

// TODO

## Composition over inheritance

// TODO

## Fail fast

Rule: Catch problems early instead of failing silently.

## Single Responsibility Principle

Rule: use functions for a single purpose

- Functions should say what they do
