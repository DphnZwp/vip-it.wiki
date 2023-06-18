## Feedback Larissa
### Ctrl+Home
Ctrl+Home werkt niet zoals het hoort. Zorg ervoor dat je met ctrl+home terug naar de bovenste menu gaat.

> Ik heb dit probleem opgelost.
-- Daphne Zwuup

```javascript
document.addEventListener('keydown', function(event) {
	if (event.ctrlKey && event.key === 'Home') {
			document.querySelector('.skip-nav-link').focus();
	}
});
```