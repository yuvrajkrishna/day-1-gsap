# element intial to final ja raha hai  to gsap.to use karna hota hai

# element final to initial jana ho toh gsap.from use karna hota hai

gsap.to("#box1",{
    x:1200,
    duration:2,
    delay:1,
})


gsap.from("#box2",{
    x:1200,
    duration:2,
    delay:1,
})


# CSS in GSAP

gsap.to('#box1',{
    x:1200,
    duration:2,
    delay:1,
    rotate:360,
    backgroundColor:lightseagreen;
    borderRadius:"50%",
    scale:0.5
})

# stagger sare element ko ek ek karke kam karta hai

# stagger me agar -1 de toh voh ulta ayega

# repeat karvane ke liye repeat ka use karte hai

# agar infinite time chalana hai toh -1 de te hai

# yoyo -- agar animation keval forward jane ka hai toh voh backward bhi ajata hai

# agar different element ko ek ke baad ek karke chalana hai toh gsap timeline  ka use karna hota hai

var tl = gsap.timeline()

tl.to("#box1",{
    x:1500,
    rotate:360,
    duration:1.5,
    delay:1
})

tl.to("#box2",{
    x:1500,
    rotate:360,
    duration:1.5,
})