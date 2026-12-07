const hamburger = document.querySelector('.menu-toggle');
const navMenu = document.querySelector('.nav-menu');
const dropdowns = document.querySelectorAll('.nav-item.dropdown');
if (hamburger && navMenu) {
    hamburger.addEventListener('click', () => {
        hamburger.classList.toggle('active');
        navMenu.classList.toggle('active');
        dropdowns.forEach(item => {
            item.classList.remove('active');
        });
    });
}
dropdowns.forEach(dropdown => {
    const link = dropdown.querySelector('.nav-link');
    const subMenu = dropdown.querySelector('.dropdown-menu');
    if (link && subMenu) {
        link.addEventListener('click', (e) => {
            if (window.innerWidth <= 768) {
                e.preventDefault();
                dropdowns.forEach(other => {
                    if (other !== dropdown) {
                        other.classList.remove('active');
                    }
                });
                dropdown.classList.toggle('active');
            }
        });
    }
});
const allLinks = document.querySelectorAll('.nav-link, .dropdown-link');
allLinks.forEach(link => {
    link.addEventListener('click', () => {
        if (link.getAttribute('href') !== '#') {
            if (hamburger) hamburger.classList.remove('active');
            if (navMenu) navMenu.classList.remove('active');
            dropdowns.forEach(item => item.classList.remove('active'));
        }
    });
});
document.addEventListener('click', (e) => {
    if (!e.target.closest('.navbar')) {
        if (hamburger) hamburger.classList.remove('active');
        if (navMenu) navMenu.classList.remove('active');
        dropdowns.forEach(item => item.classList.remove('active'));
    }
});
let resizeTimer;
window.addEventListener('resize', () => {
    clearTimeout(resizeTimer);
    resizeTimer = setTimeout(() => {
        if (window.innerWidth > 768) {
            if (hamburger) hamburger.classList.remove('active');
            if (navMenu) navMenu.classList.remove('active');
            dropdowns.forEach(item => item.classList.remove('active'));
        }
    }, 250);
});
