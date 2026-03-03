<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Interactive Talking Periodic Table</title>
<style>
body {
    font-family: Arial, sans-serif;
    background: #0f172a;
    color: white;
    text-align: center;
}

h1 {
    margin: 20px;
}

#table {
    display: grid;
    grid-template-columns: repeat(18, 60px);
    gap: 5px;
    justify-content: center;
    margin: 20px auto;
}

.element {
    background: #1e293b;
    border-radius: 8px;
    padding: 5px;
    cursor: pointer;
    transition: 0.2s;
}

.element:hover {
    background: #334155;
    transform: scale(1.1);
}
