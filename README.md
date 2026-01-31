# =============================================================================
# SPOT - buildKriging: مرحله (K-1) تنظیم پارامترها
# این کد بخشی از پیاده‌سازی تابع اصلی buildKriging در بسته SPOT است
# منبع: کتاب Forrester et al. (2008) و مستندات SPOT
# =============================================================================

buildKriging <- function(x, y, control = list()) {
  
  ## (K-1) Set Parameters
  # محاسبه ابعاد مسئله
  k <- ncol(x)          # بعد مسئله (تعداد پارامترها)
  n <- nrow(x)          # تعداد نقاط مشاهده‌شده
  
  # لیست تنظیمات پیش‌فرض (con = control defaults)
  con <- list(
    thetaLower     = 1e-4,          # حد پایین θ (برای هر بعد)
    thetaUpper     = 1e2,           # حد بالای θ
    types          = rep("numeric", k),  # نوع متغیرها (پیش‌فرض عددی)
    algTheta       = optimDE,       # الگوریتم بهینه‌سازی θ (Differential Evolution)
    budgetAlgTheta = 200,           # بودجه ارزیابی برای بهینه‌سازی θ
    optimizeP      = FALSE,         # آیا p (توان) بهینه‌سازی شود؟
    useLambda      = TRUE,          # استفاده از nugget برای نویز
    lambdaLower    = -6,            # حد پایین lambda (لگاریتمی)
    lambdaUpper    = 0,             # حد بالای lambda
    startTheta     = NULL,          # مقدار اولیه θ (اگر NULL باشد، خودکار)
    reinterpolate  = TRUE,          # استفاده از re-interpolation در نویز
    target         = "y"            # هدف مدل (y اصلی)
  )
  
  # ترکیب تنظیمات پیش‌فرض با ورودی کاربر (control)
  fit <- control
  fit$x <- x                      # اضافه کردن نقاط x به لیست
  fit$y <- y                      # اضافه کردن پاسخ‌ها y
  
  # تبدیل حدود θ به مقیاس لگاریتمی (برای پایداری بهینه‌سازی)
  LowerTheta <- rep(1, k) * log10(fit$thetaLower)
  UpperTheta <- rep(1, k) * log10(fit$thetaUpper)
  
  # ادامه کد در مراحل بعدی (K-2 و ...) ...
}
