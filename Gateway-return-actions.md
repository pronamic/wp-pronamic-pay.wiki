## iDEAL Advanced

    GET / HTTP/1.1
    trxid = ! empty
    ec = ! empty

http://domainname.tld/?trxid=1234567890&ec=1234567890

`do_action( 'pronamic_ideal_advanced_return_raw', $transaction_id, $entrance_code );`

## iDEAL InternetKassa

    GET / HTTP/1.1
    SHASIGN = ! empty

http://domainname.tld/?SHASIGN=1234567890

`do_action( 'pronamic_ideal_internetkassa_return_raw', $_GET );`

## Mollie

    GET / HTTP/1.1
    transaction_id = ! empty

http://domainname.tld/?transaction_id=1234567890

`do_action( 'pronamic_ideal_mollie_return_raw', $transaction_id );`

## OmniKassa

    POST / HTTP/1.1 
    Data = ! empty  
    Seal = ! empty

http://domainname.tld/

`do_action( 'pronamic_ideal_omnikassa_return_raw', $data, $seal );`