
const products = [
  { id: 1, name: "Wireless Headphones", category: "Electronics", price: 2499, stock: 12, rating: 4.5 },
  { id: 2, name: "Smart Watch", category: "Electronics", price: 3999, stock: 0, rating: 4.2 },
  { id: 3, name: "Cotton T-Shirt", category: "Fashion", price: 799, stock: 25, rating: 4.1 },
  { id: 4, name: "Running Shoes", category: "Fashion", price: 2199, stock: 8, rating: 4.7 },
  { id: 5, name: "Coffee Maker", category: "Home Appliances", price: 3299, stock: 5, rating: 4.3 },
  { id: 6, name: "Desk Lamp", category: "Home Appliances", price: 999, stock: 0, rating: 3.9 },
  { id: 7, name: "Bluetooth Speaker", category: "Electronics", price: 1799, stock: 18, rating: 4.6 }
];

// 1. map()
const productNames = products.map(product => product.name);
console.log("1. Product Names:", productNames);

// 2. filter()
const availableProducts = products.filter(product => product.stock > 0);
console.log("2. Available Products:", availableProducts.map(product => product.name));

// 3. reduce()
const totalPrice = products.reduce((total, product) => total + product.price, 0);
console.log("3. Total Product Price: ₹" + totalPrice);

// 4. sort()
const sortedProducts = [...products].sort((a, b) => b.price - a.price);
console.log("4. Products Sorted by Price:", sortedProducts);

// 5. find()
const highlyRated = products.find(product => product.rating >= 4.5);
console.log("5. Highly Rated Product:", highlyRated);

// 6. some()
const outOfStock = products.some(product => product.stock === 0);
console.log("6. Any Product Out of Stock:", outOfStock);

// 7. every()
const validPrices = products.every(product => product.price > 0);
console.log("7. All Prices Valid:", validPrices);

// 8. forEach()
console.log("8. Product Catalogue:");
products.forEach(product => {
  console.log(product.name + " - " + product.category);
});

