function removeOrderItem(orderInfo, position) {
  if (!Array.isArray(orderInfo.items)) {
    throw new Error("Items should be an array");
  }
  
  for (let i = 0; i < orderInfo.items.length; i++) {
    if (!orderInfo.items[i].hasOwnProperty("price") ||
        !orderInfo.items[i].hasOwnProperty("quantity")) {
      throw new Error("Malformed item");
    }
  }
  
  if (position >= orderInfo.items.length || position < 0) {
    throw new Error("Invalid position");
  }
  
  orderInfo.total -= orderInfo.items[position].price * orderInfo.items[position].quantity;
  orderInfo.items.splice(position, 1);
  
  return orderInfo;
}
