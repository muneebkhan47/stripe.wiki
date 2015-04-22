
<?php
$a = 500; 
if ($_POST) {
//    print_r($_POST);exit;
    require_once('stripe/init.php');
    \Stripe\Stripe::setApiKey("key past here");


    $receiver = \Stripe\BitcoinReceiver::create(array(
                "amount" => 2000, // amount in cents
                "currency" => "usd", // presently can only be USD
                "email" => "payinguser+fill_now@example.com" //when i comment this line and uncomment below line this not work
//                    "email" => "muneeb.khan47@gmail.com"
    ));


    $charge = \Stripe\Charge::create(array(
                "amount" => $receiver->amount,
                "currency" => $receiver->currency,
                "source" => $receiver->id,
                "description" => "Example charge"
    ));
    echo $charge;
    exit;
}
?>



<form action="" method="POST">
    <script
        src="https://checkout.stripe.com/checkout.js" class="stripe-button"
        data-key="public key paste here"
        data-image="/square-image.png"
        data-name="Demo Site"
        data-description="2 widgets ($20.00)"
        data-amount="<?php echo $a; ?>"
        data-currency="usd"
        data-bitcoin="true">
    </script>
</form>

