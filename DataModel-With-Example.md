authentication-service:

        {
            emailId:"rainarohith1@gmail.com"
            password:"abcdef12345"
            role:"reviewer" or "productOwner"
        }

reviewer-profile-service:


 reviewer:

    {
        name:"Venky"
        reviewer_image:byte[]
        credit_points:20

                  reviewsGiven: [
                    {
                        productName:"Samsung Galaxy J7"
                        review_image:byte[]
                        rating:3.5
                        price:65000
                        review_title:"Good Mobile"
                        Description:"I bought for my friend,very nice camera and fast processor"
                        updated_on:2019-07-01 21:22:05

                    },


                    {
                        productName:"Redmi Note6"
                        review_image:byte[]
                        rating:2.5
                        price:25000
                        review_title:"Bad Mobile"
                        Description:"very nice camera,but processor is slow"
                        updated_on:2019-07-01 21:22:05
                    }

                     ]
    }

productowner-profile-service:


productOwner:

    {
         name:"ramesh"
         productowner_img:byte[]

                  productsUploaded [
                       {
                          category:"Electronic devices"
                          subCategory:"Mobiles"
                          productName:"Samsung Galaxy J7"
                          productFamily:"Samsung"
                          image:byte[]
                          price:65000
                          specification:"Camera 20MP back and 8MP front camera with flashlight"
                          description:"processor is of snapdragon and support pubg game"
                          added_on:2018-10-11 12:18:10
                       },


                       {
                          category:"Electronic devices"
                          subCategory:"Mobiles"
                          productName:"Redmi Note6"
                          productFamily:"Redmi"
                          image:byte[]
                          price:25000
                          specification:"RAM of 6GB and 128GB ROM"
                          description:"processor is of qualcomm"
                          added_on:2018-10-11 12:18:10
                       }
                                           ]
    }



Addproduct-services:

                       {
                          category:"Electronic devices"
                          subCategory:"Mobiles"
                          productName:"Redmi Note6"
                          productFamily:"Redmi"
                          image:byte[]
                          price:25000
                          specification:"RAM of 6GB and 128GB ROM"
                          description:"processor is of qualcomm"
                          added_on:2018-10-11 12:18:10
                       }

review-services:

                   {
                        productName:"Redmi Note6"
                        review_image:byte[]
                        rating:2.5
                        price:25000
                        review_title:"Bad Mobile"
                        Description:"very nice camera,but processor is slow"
                        updated_on:2019-07-01 21:22:05
                    }


Recommendation Service:
 
         {
            productFamily:"Redmi"
            subCategory:"Mobiles"
            productName:Redmi Note6
            image:byte[]
            price:25,000
            rating:2.5
         }



NLP Service:

    {
      rating:2.5
    }
