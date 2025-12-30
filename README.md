<style>
.products {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;
}
.product {
    border: 1px solid #ddd;
    padding: 15px;
    text-align: center;
}
.product img {
    width: 100%;
    height: 150px;
    object-fit: cover;
}
button {
    background: green;
    color: white;
    padding: 10px;
    border: none;
    width: 100%;
    cursor: pointer;
}
</style>
