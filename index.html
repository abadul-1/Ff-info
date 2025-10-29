<?php
/*
 * Telegram MTProto Info API
 * Credit: Abadul
 * Powered by MadelineProto (MTProto servers)
 */

require_once 'madeline.php'; // MTProto লাইব্রেরি include করো

$settings = [
    'app_info' => [
        'api_id' => 1234567, // তোমার api_id
        'api_hash' => 'your_api_hash_here' // তোমার api_hash
    ],
    'logger' => [
        'logger' => 3, // 3 = only errors
    ],
    'connection_settings' => [
        'all' => [
            'proxy' => '\SocksProxy', // optional
            'timeout' => 10,
        ],
    ],
];

// MadelineProto ইনিশিয়ালাইজ
$MadelineProto = new \danog\MadelineProto\API('session.madeline', $settings);

// Telegram MTProto Server এর সাথে সংযোগ শুরু
$MadelineProto->start();

// GET method দিয়ে ID নেওয়া
$user_id = isset($_GET['id']) ? $_GET['id'] : null;

if (!$user_id) {
    echo json_encode(["status" => 0, "error" => "No Telegram user ID provided"]);
    exit;
}

try {
    // MTProto servers থেকে user info আনো
    $user = $MadelineProto->getFullUser(['id' => $user_id]);

    // response JSON format-এ পাঠাও
    echo json_encode([
        "status" => 1,
        "data" => [
            "id" => $user['user']['id'] ?? null,
            "first_name" => $user['user']['first_name'] ?? null,
            "last_name" => $user['user']['last_name'] ?? null,
            "username" => $user['user']['username'] ?? null,
            "phone" => $user['user']['phone'] ?? null,
            "bio" => $user['full']['about'] ?? null,
        ],
        "dev" => "FIGHTER"
    ], JSON_PRETTY_PRINT);

} catch (Exception $e) {
    echo json_encode([
        "status" => 0,
        "error" => $e->getMessage(),
        "source" => "MTProto servers"
    ], JSON_PRETTY_PRINT);
}
?>
